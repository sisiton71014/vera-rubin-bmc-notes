# 03. Redfish / `bmcweb` 開發實戰指南

在 NVIDIA Vera Rubin 機櫃中，**DMTF Redfish** 是唯一的 Northbound 管理介面，負責對接 NVIDIA Dynamic Power Software (DPS)、Base Command Manager (BCM) 與雲端業者的自動化叢集排程系統。而 OpenBMC 中實作 Redfish 的核心就是 **`bmcweb`**（現代 C++20 + `Boost.Asio` / `sdbusplus`）。

---

## 1. Vera Rubin 世代最重要的 Redfish 資源模型

相比傳統伺服器，Vera Rubin（如 `DGX_VR_NVL72` 模型）特別強調以下幾個 Redfish Schema 與擴充：

| Redfish URI 路徑 | 對應用途 | Vera Rubin 重點 |
| :--- | :--- | :--- |
| `/redfish/v1/Systems/<id>/Processors/<gpu_id>` | GPU / CPU 資訊 | 每個 Rubin GPU、Vera CPU 獨立呈現，含 NVLink、HBM4 與狀態 |
| `/redfish/v1/Systems/<id>/Processors/<gpu_id>/EnvironmentMetrics` | **元件級環境遙測** | **Per-Component EnvironmentMetrics**：精準監控單顆 GPU/CPU/DPU 的功耗、溫度、Power Cap 與 WPPS |
| `/redfish/v1/Chassis/<id>/ThermalSubsystem/LeakDetection` | **液冷與漏液監控** | 對應全液冷架構，暴露漏液感測器狀態、進/出水溫與壓力 |
| `/redfish/v1/TelemetryService/MetricReports` | **高頻遙測串流** | 一次請求打包多個感測器指標，降低 HTTP Overhead，符合 Hyperscaler GPU Profile |
| `/redfish/v1/EventService/Subscriptions` | **事件推播** | 漏液告警、GPU Xid/SXid 錯誤、Power Brake 主動 Push 到上層控制器 |
| `/redfish/v1/UpdateService/update-multipart` | **韌體統一更新** | 上傳 PLDM `.fwpkg`，透過 `pldmd` 統一更新 BMC/ERoT/GPU/DPU/NIC |
| `/redfish/v1/Systems/<id>/LogServices/Dump` | **RAS 診斷傾印** | 觸發並下載 GPU Crash Dump、CPU CPER、BMC Debug Log |

---

## 2. `bmcweb` 核心開發模式（C++20 非同步架構）

`bmcweb` 是**單執行緒（Single-threaded Event Loop）非同步架構**！寫 `bmcweb` 程式碼的第一條鐵律是：**絕對不能在 Handler 中做任何阻塞（Blocking）操作**（例如同步 D-Bus 呼叫、同步檔案 I/O 或 `sleep`），否則會卡住整個 BMC 的 Redfish 回應。

### 2.1 新增或擴充一個 Redfish Route 的標準寫法

以下示範如何在 `bmcweb` 中註冊一個非同步 GET Route，從 D-Bus（例如 `nsmd` 或 `dbus-sensors`）抓取單顆 Rubin GPU 的功耗與功耗上限（PowerLimitWatts）：

```cpp
// 位於 redfish-core/lib/processor.hpp 或 environment_metrics.hpp
#include "app.hpp"
#include "async_resp.hpp"
#include "dbus_utility.hpp"
#include "query.hpp"
#include "registries/privilege_registry.hpp"

namespace redfish
{

inline void handleProcessorEnvironmentMetricsGet(
    App& app, const crow::Request& req,
    const std::shared_ptr<bmcweb::AsyncResp>& asyncResp,
    const std::string& systemId, const std::string& processorId)
{
    // 1. 支援 Redfish $select / $expand 等 Query 參數檢查
    if (!redfish::setUpRedfishRoute(app, req, asyncResp))
    {
        return;
    }

    // 2. 填入基本 Redfish Metadata
    asyncResp->res.jsonValue["@odata.type"] =
        "#EnvironmentMetrics.v1_3_0.EnvironmentMetrics";
    asyncResp->res.jsonValue["@odata.id"] = boost::urls::format(
        "/redfish/v1/Systems/{}/Processors/{}/EnvironmentMetrics",
        systemId, processorId);
    asyncResp->res.jsonValue["Id"] = "EnvironmentMetrics";
    asyncResp->res.jsonValue["Name"] = processorId + " Environment Metrics";

    // 3. 透過非同步 D-Bus 呼叫取得 nsmd / dbus-sensors 上的功耗屬性
    //    注意：使用 shared_ptr<AsyncResp>，當所有非同步 callback 結束並釋放
    //    asyncResp 時，bmcweb 會自動將 jsonValue 序列化並回傳給 Client！
    std::string dbusPath =
        "/xyz/openbmc_project/sensors/power/" + processorId + "_Power";

    dbus::utility::getProperty<double>(
        "xyz.openbmc_project.NSM",
        dbusPath,
        "xyz.openbmc_project.Sensor.Value",
        "Value",
        [asyncResp](const boost::system::error_code& ec, double watts) {
            if (ec)
            {
                BMCWEB_LOG_WARNING("Failed to get GPU power: {}", ec.message());
                return;
            }
            asyncResp->res.jsonValue["PowerWatts"]["Reading"] = watts;
        });
}

inline void requestRoutesProcessorEnvironmentMetrics(App& app)
{
    BMCWEB_ROUTE(
        app, "/redfish/v1/Systems/<str>/Processors/<str>/EnvironmentMetrics/")
        .privileges(redfish::privileges::getEnvironmentMetrics)
        .methods(boost::beast::http::verb::get)(
            std::bind_front(handleProcessorEnvironmentMetricsGet, std::ref(app)));
}

} // namespace redfish
```

### 2.2 `AsyncResp` 生命週期機制（必懂！）
* `std::shared_ptr<bmcweb::AsyncResp>` 是整個 `bmcweb` 的靈魂。
* 當你在一個 Handler 裡面同時發出 5 個非同步 D-Bus 查詢（分別查溫度、功耗、Power Cap、WPPS、健康狀態），每個 Lambda Callback 都捕獲了一份 `asyncResp`。
* 直到**最後一個 Callback 執行完畢**、`asyncResp` 的 Reference Count 歸零觸發解構子時，`bmcweb` 才會自動把組裝好的 JSON 送出 HTTP Response。
* **常見地雷**：若不小心造成 `shared_ptr` 循環參考，HTTP Request 就會永遠掛住直到 Timeout！

---

## 3. Redfish TelemetryService 與高頻遙測

在 72-GPU 機櫃中，如果上層監控系統每秒對每顆 GPU 的 `EnvironmentMetrics` 個別發 HTTP GET，BMC CPU 會直接被打滿。正確做法是使用 **TelemetryService**：

1. **建立 MetricReportDefinition**：將多個 GPU 溫度、功耗、HBM4 溫度打包成單一 Report。
2. **讀取整合報表**：上層只需打單一 URI（`/redfish/v1/TelemetryService/MetricReports/<id>`）或透過 EventService Push 接收。
3. **底層實作**：由 OpenBMC 的 `telemetry` daemon（`xyz.openbmc_project.Telemetry`）訂閱 D-Bus 或共享記憶體感測器，`bmcweb` 只負責把組裝好的報表轉成 JSON。

---

## 4. Redfish 常用測試與驗證工具

### 4.1 `curl` 快速測試指令
```bash
# 設定 BMC IP 與憑證（開發環境）
BMC="https://192.168.1.100"
AUTH="root:0penBmc"

# 1. 查詢單顆 Rubin GPU 的 EnvironmentMetrics
curl -sk -u $AUTH "$BMC/redfish/v1/Systems/system/Processors/GPU_0/EnvironmentMetrics" | jq .

# 2. 設定 GPU Power Cap（PATCH）
curl -sk -u $AUTH -X PATCH \
  -H "Content-Type: application/json" \
  -d '{"PowerLimitWatts": {"SetPoint": 1200, "ControlMode": "Automatic"}}' \
  "$BMC/redfish/v1/Systems/system/Processors/GPU_0/EnvironmentMetrics"

# 3. 檢查液冷與漏液感測器狀態
curl -sk -u $AUTH "$BMC/redfish/v1/Chassis/ComputeTray_0/ThermalSubsystem/LeakDetection" | jq .

# 4. 上傳 PLDM Firmware Package (.fwpkg) 進行更新
curl -sk -u $AUTH -X POST \
  -H "Content-Type: multipart/form-data" \
  -F "UpdateParameters={\"Targets\":[]};type=application/json" \
  -F "UpdateFile=@vr_bundle.fwpkg;type=application/octet-stream" \
  "$BMC/redfish/v1/UpdateService/update-multipart"
```

### 4.2 DMTF 官方合規驗證工具（CI/CD 必跑）
在提交任何 `bmcweb` 修改前，務必跑過 DMTF 官方驗證工具，確保 Schema、型別與互操作性完全合規：
* **[Redfish-Service-Validator](https://github.com/DMTF/Redfish-Service-Validator)**：檢查所有回傳 JSON 是否嚴格符合 DMTF CSDL/JSON Schema（型別錯誤、必填欄位遺漏都會報 FAIL）。
* **[Redfish-Interop-Validator](https://github.com/DMTF/Redfish-Interop-Validator)**：搭配 **OCP / GPU Management Interoperability Profile** 驗證是否滿足 Hyperscaler 的必備欄位與效能規範。

---

## 5. `bmcweb` 效能與記憶體調校注意事項

1. **避免過度使用 `$expand`**：在 72-GPU 或多感測器節點上，不加限制的 `$expand=.($levels=6)` 會瞬間產生數十 MB JSON，導致 BMC OOM（Out of Memory）。開發時應在 `bmcweb` 中合理限制最大 Expand 層數與回應大小。
2. **善用 `GetManagedObjects` / `GetSubTree`**：若要一次讀取數十個感測器，盡量用單次 `GetManagedObjects` 取代數十次單獨的 `GetProperty`，大幅降低 D-Bus IPC 延遲。
3. **開啟 Meson Debug / Unit Test**：開發 `bmcweb` 時可直接在 x86 Linux 主機上用 Meson 跑 Unit Tests（`meson test -C build`），不需要每次都透過 Yocto 燒錄到 AST2700 板子上驗證邏輯。
