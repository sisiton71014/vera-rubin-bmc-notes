# 01. MCTP / PLDM / NSM 封包流程與 OpenBMC 實作指南

在 NVIDIA Vera Rubin（VR NVL72 / NVL144）世代，傳統 IPMI 與純 I2C 暫存器輪詢已無法支撐數十顆 GPU、CPU、DPU、NVSwitch 與 Retimer 的高頻遙測與韌體管理。整個底層通訊完全建立在 **Linux `AF_MCTP` + `mctpd` + `pldmd` + `nsmd`** 之上。

---

## 1. 整體架構與資料流

```mermaid
flowchart TB
    subgraph Northbound["Northbound (Redfish)"]
        BMCWEB["bmcweb (C++20 / Boost.Asio)"]
    end

    subgraph OpenBMC["OpenBMC User-space (D-Bus)"]
        PLDM["pldmd\n(DMTF PLDM Type 0/2/4/5)"]
        NSM["nsmd\n(NVIDIA System Management)"]
        SPDM["spdmd\n(Attestation / Auth)"]
        MCTPD["mctpd\n(EID 分配 & 拓撲路由)"]
    end

    subgraph Kernel["Linux Kernel (AST2700 ARM64)"]
        AFMCTP["AF_MCTP Socket Layer\n(SOCK_DGRAM)"]
        DRV_I3C["mctp-i3c"]
        DRV_I2C["mctp-i2c"]
        DRV_PCIE["mctp-pcie-vdm / USB"]
    end

    subgraph Hardware["Vera Rubin Hardware Endpoints"]
        GPU["Rubin GPU (EID x)"]
        CPU["Vera CPU (EID y)"]
        DPU["BlueField-4 DPU (EID z)"]
        EROT["ERoT / NVSwitch"]
    end

    BMCWEB <-->|D-Bus| PLDM
    BMCWEB <-->|D-Bus| NSM
    BMCWEB <-->|D-Bus| SPDM
    PLDM <-->|AF_MCTP| AFMCTP
    NSM <-->|AF_MCTP| AFMCTP
    SPDM <-->|AF_MCTP| AFMCTP
    MCTPD <-->|Netlink / Control| AFMCTP
    AFMCTP <--> DRV_I3C & DRV_I2C & DRV_PCIE
    DRV_I3C & DRV_I2C & DRV_PCIE <--> GPU & CPU & DPU & EROT
```

---

## 2. MCTP 封包結構與 `AF_MCTP` 運作機制

### 2.1 MCTP 封包格式（Transport Header）
每一個 MCTP 封包在進入物理層（I2C / I3C / PCIe VDM / USB）封裝前，都包含 4-byte 的 **MCTP Transport Header**：

| Byte | Bits | 欄位 | 說明 |
| :--- | :--- | :--- | :--- |
| 0 | 3:0 | `Hdr Ver` | 固定 `0x1` |
| 1 | 7:0 | `Dest EID` | 目標裝置的 Endpoint ID（`0x00` 為未分配、`0xFF` 為廣播） |
| 2 | 7:0 | `Src EID` | 來源端點 EID（例如 BMC 本身的 EID，常見為 `0x08`） |
| 3 | 7 | `SOM` | Start of Message（第一包設 1） |
| 3 | 6 | `EOM` | End of Message（最後一包設 1；單包訊息則 `SOM=1, EOM=1`） |
| 3 | 5:4 | `Pkt Seq` | 分段封包序號（0~3 循環），供接收端重組 |
| 3 | 3 | `TO` | Tag Owner（請求方設 1，回應方設 0） |
| 3 | 2:0 | `Msg Tag` | 訊息標籤（0~7），用來配對 Request / Response |

緊接在 Transport Header 後面的是 **Message Header（Byte 4）**：
* Bit 7：`IC`（Integrity Check，是否有附加 MIC）
* Bit 6:0：`Message Type`：
  * `0x00`：MCTP Control（由 `mctpd` 處理：Set EID、Get Routing Table 等）
  * `0x01`：PLDM（由 `pldmd` 處理）
  * `0x05`：SPDM（由 `spdmd` 處理）
  * `0x7E`：Vendor Defined - PCI（**NVIDIA NSM 使用此類型！**，後面帶 2-byte PCI Vendor ID `0x10DE`）
  * `0x7F`：Vendor Defined - IANA

### 2.2 Linux Kernel `AF_MCTP` Socket 實作重點
早期的 OpenBMC 使用 `libmctp` + `mctp-demux-daemon` 在 user-space 做封包轉發，效能瓶頸明顯。現代 OpenBMC（含 AST2700 / Vera Rubin）全面改用 Linux Kernel 原生的 **`AF_MCTP`**（`SOCK_DGRAM`）：

```c
// OpenBMC daemon (如 pldmd / nsmd) 建立 AF_MCTP Socket 的典型流程
int fd = socket(AF_MCTP, SOCK_DGRAM, 0);

// 針對高密度 GPU 機櫃，nsmd 必須加大接收緩衝區，避免事件風暴 (Event Burst) 掉包
int rcvbuf = 2 * 1024 * 1024; // 2MB
setsockopt(fd, SOL_SOCKET, SO_RCVBUFFORCE, &rcvbuf, sizeof(rcvbuf));

// 綁定特定 Message Type（例如 0x01=PLDM 或 0x7E=Vendor-PCI）
struct sockaddr_mctp addr = {0};
addr.smctp_family = AF_MCTP;
addr.smctp_network = MCTP_NET_ANY;
addr.smctp_addr.s_addr = MCTP_ADDR_ANY;
addr.smctp_type = 0x7E; // VDM PCI (NSM)
addr.smctp_tag = MCTP_TAG_OWNER;

bind(fd, (struct sockaddr *)&addr, sizeof(addr));
```

---

## 3. PLDM 流程與 OpenBMC `pldmd` 實作

`pldmd` 使用 `libpldm` 編解碼 DMTF 標準封包，在 Vera Rubin 中最關鍵的兩個功能是 **Platform Monitoring (Type 2)** 與 **Firmware Update (Type 5)**。

### 3.1 PLDM Header 結構（3 bytes）
* Byte 0：`Rq(1) | D(1) | Rsvd(1) | Instance ID(5)`
* Byte 1：`Hdr Ver(2) | PLDM Type(6)`（`0x00`=Base, `0x02`=Platform, `0x04`=FRU, `0x05`=FWUP）
* Byte 2：`PLDM Command Code`

### 3.2 PLDM Firmware Update (Type 5) 完整狀態機
在 Vera Rubin 機櫃中，透過 Redfish `UpdateService` 上傳一個複合式 `.fwpkg`（PLDM Package）後，`pldmd`（UA, Update Agent）與目標裝置（FD, Firmware Device，如 ERoT / GPU / NIC）的互動流程如下：

```mermaid
sequenceDiagram
    participant UA as BMC (pldmd / Update Agent)
    participant FD as Target Device (ERoT / GPU / NIC)

    UA->>FD: QueryDeviceIdentifiers (比對 PCI VID/DID/UUID)
    FD-->>UA: Device Identifiers
    UA->>FD: GetFirmwareParameters (讀取目前版本與 Component ID)
    FD-->>UA: Active / Pending Versions
    UA->>FD: RequestUpdate (宣告 Package 大小與 Component 數量)
    FD-->>UA: Ready
    UA->>FD: PassComponentTable (傳遞各元件 metadata)
    FD-->>UA: Component Accepted
    UA->>FD: UpdateComponent (開始更新指定元件)
    FD-->>UA: Ready for Download
    loop 分塊下載影像檔
        FD->>UA: RequestFirmwareData (Offset, Length)
        UA-->>FD: Firmware Data Chunk
    end
    FD->>UA: TransferComplete (下載完成)
    FD->>UA: VerifyComplete (簽章與雜湊驗證通過)
    FD->>UA: ApplyComplete (寫入 Flash 完成)
    UA->>FD: ActivateFirmware (啟用新韌體 / 等待 Reset)
```

> **實務坑點**：若某個裝置（例如 ERoT）正在做 RSA/ECDSA 簽章驗證，時間可能較長，若 `pldmd` 的 Timeout 設定過短，會誤判成更新失敗。

---

## 4. NVIDIA NSM（NVIDIA System Management）與 `nsmd`

標準 PLDM 無法完整覆蓋 NVIDIA 獨有的高階遙測與控制需求（如 HBM4 Row Remapping、NVLink 6 錯誤計數、Workload Power Profile 等），因此 NVIDIA 定義了 **NSM 協定**，由 OpenBMC 中的 **`nsmd`** 負責實作。

### 4.1 NSM 封包格式（跑在 MCTP Type `0x7E` 上）
```text
[MCTP Transport Header (4B)]
[MCTP Msg Type = 0x7E (1B)]
[PCI Vendor ID = 0x10DE (2B, Big-Endian)]
[NSM Instance ID / Rq / D (1B)]
[OCP Version (3b) | NVIDIA Msg Type (5b)]  <-- 區分 Device Cap / Telemetry / Platform / Diagnostics 等
[Command Code (1B)]
[Data Size / Payload ...]
```

### 4.2 `nsmd` 的效能最佳化設計
在 Vera Rubin 單一 Compute Tray（多顆 GPU + CPU + DPU）上，同時輪詢數百個感測器與錯誤計數器會帶來極大的 CPU 與 D-Bus 壓力，`nsmd` 採用了幾個關鍵設計：
1. **事件驅動 + 非同步協程（C++20 Coroutines）**：避免為每個 EID 開獨立 Thread，改用 `sdeventplus` + Coroutine 並發送出多個 MCTP Request。
2. **Priority Polling（分級輪詢）**：高敏感度感測器（如 GPU 溫度、瞬間功耗、漏液/告警狀態）高頻輪詢；低頻資訊（如 Inventory、序號、韌體版本）僅在開機或熱插拔事件時查詢。
3. **共享記憶體遙測（`memfd` / Shared Memory）**：對於高頻更新的數值型遙測，減少走 D-Bus `PropertiesChanged` Signal 的開銷，避免塞爆 `dbus-daemon`（`dbus-broker`）。
4. **進度計數器與背壓控制**：當 GPU 發生 Xid / SXid 錯誤風暴時，透過加大 `SO_RCVBUFFORCE` 與批次處理（Batching）防止 `nsmd` 遺漏關鍵故障日誌。

---

## 5. OpenBMC 常用除錯指令（Bring-up 必背）

### 5.1 檢查 MCTP 介面、路由與 EID
```bash
# 查看所有 MCTP 網路介面（如 mctpi2c3, mctpi3c0, mctppcie0）
mctp link

# 查看目前配置的所有 MCTP EID 與路由表
mctp addr
mctp route

# 透過 D-Bus 檢視 mctpd 探索到的端點清單
busctl tree au.com.codeconstruct.MCTP1
busctl introspect au.com.codeconstruct.MCTP1 /au/com/codeconstruct/mctp1/networks/1/endpoints/12
```

### 5.2 使用 `pldmtool` 手動打封包測試
```bash
# 取得目標 EID=12 支援的 PLDM Types
pldmtool base GetPLDMTypes -m 12

# 讀取目標 EID=12 的 PDR (Platform Descriptor Records)
pldmtool platform GetPDR -m 12 -d 0

# 讀取目標 EID=12 的所有 FRU 資訊
pldmtool fru GetFRURecordTable -m 12

# 查詢韌體版本資訊 (Type 5)
pldmtool fw_update GetFwParams -m 12
```

### 5.3 使用 `nsmtool` 與 `busctl` 檢查 NSM 狀態
```bash
# 查詢 NSM 裝置支援的 Message Types (範例指令，視平台版本微調)
nsmtool base GetSupportedNvidiaMessageTypes -m 12

# 檢查 nsmd 在 D-Bus 上暴露的所有物件
busctl tree xyz.openbmc_project.NSM

# 即時監看 nsmd / pldmd / mctpd 日誌
journalctl -u mctpd -u pldmd -u nsmd -f
```
