# NVIDIA Vera Rubin BMC 開發必備知識與技術指南

> 面向 BMC / OpenBMC 韌體工程師的 **NVIDIA Vera Rubin (VR NVL72 / NVL144)** 世代系統管理與開發知識整理。

> [!WARNING]
> 本筆記依公開資料整理，Vera Rubin 平台細節（NSM 封包格式、`nsmtool` 指令、Redfish 擴充路徑、DTS 位址等）可能與 NVIDIA NDA 文件或實際韌體版本不同，實作前請以官方規格與原始碼為準。

---

## 深入技術專題（Deep-Dive Guides）

| 專題 | 內容涵蓋 |
| :--- | :--- |
| [01. MCTP / PLDM / NSM 封包流程與 OpenBMC 實作](docs/01-mctp-pldm-nsm-openbmc.md) | `AF_MCTP`、`mctpd`、`pldmd`、`nsmd` 架構、封包格式、PLDM FWUP 狀態機與除錯指令 |
| [02. AST2700 DTS 撰寫與硬體 Bring-up 實戰](docs/02-ast2700-dts-bringup.md) | AST2600 vs AST2700 差異、64-bit `aspeed-g7.dtsi`、I2C/Mux/I3C/GPIO 範例與 EVT 檢查清單 |
| [03. Redfish / `bmcweb` 開發實戰](docs/03-redfish-bmcweb-dev.md) | Per-Component `EnvironmentMetrics`、`bmcweb` 非同步 C++20 寫法、TelemetryService、`curl` 與 Validator |

---

## 目錄

1. [Vera Rubin 平台架構總覽](#1-vera-rubin-平台架構總覽)
2. [硬體管理拓撲：BMC、HMC、SMC 與 DC-SCM](#2-硬體管理拓撲bmchmcsmc-與-dc-scm)
3. [BMC 晶片與硬體介面（AST2700 / I3C / USB / PCIe）](#3-bmc-晶片與硬體介面ast2700--i3c--usb--pcie)
4. [OpenBMC 軟體架構與 NVIDIA 客製化堆疊](#4-openbmc-軟體架構與-nvidia-客製化堆疊)
5. [核心管理協定：MCTP / PLDM / NSM / Redfish](#5-核心管理協定mctp--pldm--nsm--redfish)
6. [安全性與信任根（ERoT / SPDM / Attestation）](#6-安全性與信任根erot--spdm--attestation)
7. [高功耗、電力平滑與全液冷管理](#7-高功耗電力平滑與全液冷管理)
8. [RAS（可靠性、可用性、可維護性）與除錯實務](#8-ras可靠性可用性可維護性與除錯實務)
9. [Bring-up 常見工作與學習路線圖](#9-bring-up-常見工作與學習路線圖)

---

## 1. Vera Rubin 平台架構總覽

NVIDIA **Vera Rubin** 是繼 Blackwell 之後的下一代機櫃級（Rack-Scale）AI 工廠平台，採用第三代 **MGX 模組化參考架構** 與 **OCP** 標準，核心特色包括：

- **運算核心**：
  - **Vera CPU**：客製化 ARM 架構伺服器處理器，與 Rubin GPU 高速互連。
  - **Rubin GPU**：雙 Compute Die 封裝設計，搭載 **HBM4** 記憶體與 **NVLink 6**。
  - **機櫃規模（NVL72 / NVL144）**：單一機櫃整合 72 顆 Rubin GPU 封裝（144 顆 GPU Compute Die）與 36 顆 Vera CPU，將整個機櫃視為「單一超級電腦」管理。
- **網路與上下文記憶體（Context Memory）**：
  - **ConnectX-9 SuperNIC** 與 **Spectrum-6 Ethernet**。
  - **BlueField-4 DPU**（搭配 STX / CMX 平台），負責 KV Cache 卸載、高速儲存加速與多租戶安全隔離。
- **機構與散熱革新**：
  - 採用 **無纜線（Cable-free）、無軟管（Hose-free）、無風扇（Fanless）** 的 Compute Tray 設計，透過機背盲插（Blind-mate）連接液冷歧管、高速背板與 5,000A 級匯流排（Busbar）。
  - 單櫃功耗邁向 **200kW+（甚至 250kW 等級）**，全面採用 **45°C 溫水直液冷（DLC）**，並支援 800VDC 高壓直流供電架構。

對 BMC 工程師來說，這代表管理邊界已從「單台 1U/2U 伺服器」全面演進為 **「高密度、全液冷、多節點協同的機櫃級分散式系統」**。

---

## 2. 硬體管理拓撲：BMC、HMC、SMC 與 DC-SCM

在 Vera Rubin 機櫃中，管理控制器呈現分層式架構：

| 元件 | 全名 / 角色 | 主要職責 |
| :--- | :--- | :--- |
| **BMC** | Baseboard Management Controller | 位於 Compute Tray / Switch Tray / BlueField-4 擴充 Tray 上，負責該 Tray 的開關機時序、感測器監控、韌體更新、Redfish API 與帶外管理（OOB）。 |
| **HMC** | HGX Management Controller | 在 NVIDIA HGX 架構中位於 GPU Baseboard 上，負責管理 GPU / NVSwitch（Rubin 世代實際拓撲依 NVIDIA 平台文件為準）；在 NVIDIA 參考架構中，BMC 常透過高速介面（如 USB/Ethernet 或 PCIe/MCTP）與 HMC/GPU 溝通。 |
| **RMC / CMC** | Rack / Chassis Management Controller | 機櫃級總管，統籌所有 Compute Tray、Switch Tray、Power Shelf（電源櫃）與 CDU（冷卻液分配單元）的功耗分配、漏液保護與機櫃級 RAS。 |
| **ERoT** | External Root of Trust | 硬體信任根晶片（如 NVIDIA 客製 RoT），負責驗證 BMC、BIOS/UEFI、GPU、NVSwitch 等韌體簽章與啟動鏈安全。 |
| **CPLD / FPGA** | Complex Programmable Logic Device | 負責極低延遲的 Power Sequencing（上電時序）、熱插拔控制、GPIO 擴充、漏液緊急斷電（EPO）與硬體 Watchdog。 |

> **重點觀念**：做 Vera Rubin BMC 時，不能只看單顆 BMC，必須清楚 **BMC ↔ CPLD ↔ ERoT ↔ HMC ↔ GPU/CPU/DPU ↔ RMC** 之間的通訊路徑與權責切分。

---

## 3. BMC 晶片與硬體介面（AST2700 / I3C / USB / PCIe）

### 3.1 ASPEED AST2700 世代演進
相比 Blackwell 世代大量使用的 AST2600（ARM Cortex-A7 雙核），Vera Rubin 世代廣泛導入 **ASPEED AST2700**（以及搭配的 AST2600/AST1700 I/O 擴充）：
- **64-bit ARM 架構（Cortex-A35 四核）**，大幅提升 Redfish 併發查詢、遙測資料處理與加解密效能。
- 支援更高頻寬的 **PCIe Gen4**、**USB 3.x / 2.0**、**DDR5** 記憶體，以及更豐富的 **I3C** 與 **I2C/SMBus** 控制器。
- 內建更強的硬體安全引擎（Caliptra / RoT 整合能力）。

### 3.2 必備硬體匯流排知識
- **I2C / SMBus / PMBus**：傳統電壓/電流/溫度感測器、VR（Voltage Regulator）、EEPROM（FRU）、CPLD 溝通。需熟悉 I2C Mux/Switch（如 PCA9548）拓撲與 Bus Hang 恢復機制。
- **I3C（MIPI I3C）**：在 Rubin 世代扮演關鍵角色！速率遠高於 I2C（可達 12.5MHz）、支援動態位址分配（DAA）、In-Band Interrupt（IBI），常用於 **MCTP over I3C** 與高速感測器/裝置管理。
- **PCIe VDM（Vendor Defined Messages）**：用於 **MCTP over PCIe**，是 BMC 與高階 GPU、DPU、SuperNIC 進行大流量遙測（Telemetry）與 Crash Dump 傳輸的關鍵通道。
- **SPI / eSPI / QSPI**：連接 BMC Flash（NOR/eMMC）、Host SPI Flash（與 ERoT 共同保護）、以及 Host-BMC 介面。
- **UART / SOL（Serial Over LAN）**：Vera CPU、BlueField-4 DPU、GPU Debug Console 存取。
- **NC-SI / RGMII / USB Ethernet**：帶外管理網路與內部點對點管理連線（例如 BMC ↔ HMC 或 BMC ↔ DPU）。

---

## 4. OpenBMC 軟體架構與 NVIDIA 客製化堆疊

NVIDIA 的 Vera Rubin 平台全面以 **OpenBMC**（以及 NVIDIA 客製化分支如 `nvbmc` / 上游貢獻）作為核心韌體框架。

### 4.1 Yocto Project / BitBake 基礎
- 熟悉 `meta-openbmc`、`meta-aspeed`、`meta-nvidia` 等 Layer 架構。
- 能夠撰寫與修改 `.bb` / `.bbappend` Recipe、Linux Kernel Device Tree（`.dts` / `.dtsi`）與 Machine Config。
- 了解 Dual-Image / A-B Partition 韌體更新與 Rollback 機制。

### 4.2 OpenBMC 核心元件
- **systemd & D-Bus**：OpenBMC 採用微服務架構，所有 Daemon 透過 D-Bus 溝通（`sdbusplus`）。必須熟練使用 `busctl` 檢查物件路徑、介面與屬性。
- **bmcweb**：C++ 撰寫的高效能 Web Server，負責實作 **Redfish RESTful API**、EventService（SSE / Push）、TelemetryService 與 WebUI。
- **Entity Manager & dbus-sensors**：透過 JSON 設定檔動態偵測硬體 FRU 並建立感測器（`hwmonsensor`、`psusensor`、`nvmesensor`、`intelcpusensor` 等）。
- **Phosphor 系列服務**：
  - `phosphor-state-manager`（電源與主機狀態機）
  - `phosphor-logging`（錯誤日誌與 SEL/Redfish LogEntry）
  - `phosphor-software-manager`（韌體映像檔更新流程）
  - `phosphor-pid-control`（散熱控制 / 液冷閥門與風扇 PID 控制）
- **NVIDIA 專屬服務（`nsmd` 等）**：處理 NVIDIA System Management 協定，將 GPU/NVSwitch/Retimer 的遙測、功耗設定、錯誤計數與除錯資訊對接到 D-Bus 與 `bmcweb`。

---

## 5. 核心管理協定：MCTP / PLDM / NSM / Redfish

在 Vera Rubin 這種高度複雜的 AI 伺服器中，傳統 IPMI 幾乎已被淘汰，核心完全建立在 **DMTF 標準協定堆疊** 與 **NVIDIA NSM** 之上：

```text
+-------------------------------------------------------+
| Northbound API: DMTF Redfish (HTTPS / JSON / Event)   |
+-------------------------------------------------------+
| OpenBMC D-Bus & Services (bmcweb / pldmd / nsmd)      |
+-------------------------------------------------------+
| Application Layer: PLDM  |  SPDM  |  NSM (NVIDIA)     |
+-------------------------------------------------------+
| Transport Layer:   MCTP (Management Component Trans.) |
+-------------------------------------------------------+
| Physical Layer:    PCIe VDM | I3C | SMBus/I2C | USB   |
+-------------------------------------------------------+
```

### 5.1 MCTP（Management Component Transport Protocol）
- 跨物理匯流排的訊息封包傳輸層，每個受管端點（GPU、CPU、DPU、NIC、Retimer、ERoT）都有獨立的 **EID（Endpoint ID）**。
- 必懂概念：EID 靜態/動態分配、MCTP Routing（跨 Bus 轉發）、封包分段重組（Fragmentation / Reassembly）、Linux Kernel MCTP Subsystem（`mctpd`）。

### 5.2 PLDM（Platform Level Data Model）
- 跑在 MCTP 之上的標準資料模型：
  - **PLDM Type 0 (Base)**：版本與能力協商。
  - **PLDM Type 2 (Platform Monitoring & Control)**：PDR（Platform Descriptor Records）、感測器讀取、狀態事件回報。
  - **PLDM Type 4 (FRU)**：硬體資產資訊讀取。
  - **PLDM Type 5 (Firmware Update)**：極重要！標準化韌體更新包格式（PLDM FWUP Package），用來透過 BMC 統一更新 GPU、NIC、ERoT、CPLD 等元件韌體。

### 5.3 NSM（NVIDIA System Management）
- NVIDIA 在 MCTP（Vendor-Defined Message Type）之上定義的專屬管理協定。
- 用於存取標準 PLDM 尚未涵蓋的 NVIDIA 深度功能：
  - GPU / HBM4 / NVLink 6 細粒度遙測與錯誤計數（ECC、CRC、Replay count）。
  - **WPPS（Workload Power Profile Settings）** 與動態功耗上限設定。
  - GPU Crash Dump / Telemetry Dump 收集與診斷。

### 5.4 DMTF Redfish 與 GPU Management Interoperability Profile
- **Per-Component EnvironmentMetrics**：Vera Rubin（如 `DGX_VR_NVL72` 模型）強調元件級（Per-Component）的環境遙測，能精準定位到單顆 Rubin GPU、Vera CPU、ConnectX-9 或 BlueField-4 的溫度與功耗。
- **高速遙測串流（TelemetryService / MetricReport）**：滿足 Hyperscaler 對低延遲、高頻率（例如秒級或毫秒級）GPU 指標收集的需求。
- **與上層軟體整合**：對接 NVIDIA Dynamic Power Software (DPS)、Base Command Manager (BCM) 與雲端業者的 Fleet Management 系統。

---

## 6. 安全性與信任根（ERoT / SPDM / Attestation）

AI 工廠對機密運算（Confidential Computing）與供應鏈安全要求極高，BMC 工程師必須掌握：

- **Hardware Root of Trust（ERoT）**：
  - 開機驗證鏈（Secure Boot）：ERoT 先驗證 BMC Firmware（包含 U-Boot、Kernel、RootFS）簽章，通過後才釋放 Reset 讓 BMC 啟動。
  - 韌體回滾保護（Anti-Rollback / Security Version Number, SVN）與損壞自動復原（Recovery）。
- **SPDM（Security Protocol and Data Model）**：
  - 跑在 MCTP 之上，用於 **裝置身份認證（Device Authentication）**、**量測值驗證（Measurement / Attestation）** 與 **加密通道建立（Secured Session）**。
  - 確保插在機櫃中的每一顆 Rubin GPU、BlueField-4 DPU 與 NIC 都是正版且執行未遭竄改的韌體。
- **BMC 本身安全強化**：
  - TLS 1.3 / mTLS、RBAC（Role-Based Access Control）、禁用不安全協定（如明文 HTTP、未加密 IPMI RMCP）、除錯介面（JTAG/UART）在量產模式下的安全鎖定（Debug Token 解鎖機制）。

---

## 7. 高功耗、電力平滑與全液冷管理

Vera Rubin 單櫃功耗突破 200kW，傳統風冷伺服器的溫控邏輯完全不適用，BMC 必須處理全新的物理挑戰：

- **液冷監控與漏液保護（Leak Detection）**：
  - 監控液冷迴路的進/出水溫度（Inlet / Outlet Temp）、壓力、流速與 CDU 狀態。
  - **漏液偵測感測器（Leak Detection Sensors）**：一旦偵測到漏液，必須透過硬體/CPLD 與 BMC/RMC 聯動，在毫秒級別觸發告警、優雅降載或緊急斷電（EPO），同時透過 Redfish EventService 上報。
- **電力平滑與動態功耗管理（Power Capping / Power Smoothing）**：
  - AI 訓練與推理（尤其是 MoE / Agentic AI）會產生極劇烈的瞬間電流波動（di/dt）。
  - BMC 需配合 Power Shelf、VR 與 NVIDIA Dynamic Power Software，管理 **Power Capping**、**Workload Power Profile（WPPS）**、**EDPp（Peak Power）** 與緊急降頻（Power Brake / PROCHOT）訊號。

---

## 8. RAS（可靠性、可用性、可維護性）與除錯實務

在 72-GPU / 144-Die 的超大 NVLink 域中，任何一顆元件失效都可能導致整個訓練任務中斷，因此 **RAS** 是 Vera Rubin 的重中之重：

- **故障隔離與預測性維護**：
  - 收集來自 Vera CPU（CPER / ACPI APEI / BERT）、Rubin GPU（Xid / SXid 錯誤、HBM4 ECC/Row Remapping）、NVLink 6 的錯誤紀錄。
  - 透過 Redfish `LogService` / `DiagnosticData` 提供標準化的 Crash Dump 與 Debug Package，讓上層叢集排程器能迅速隔離故障節點。
- **線上韌體更新與低停機維護**：
  - 支援無中斷或最小中斷的 BMC 重啟（BMC Live Reboot 不影響 Host 運行）。
  - 確保盲插 Tray 熱抽換後的自動探索（Auto-Discovery）與韌體合規檢查（Firmware Compliance Check）。

---

## 9. Bring-up 常見工作與學習路線圖

如果你即將投入或轉往 Vera Rubin BMC 開發，建議按以下順序建立戰力：

### 階段一：打穩 OpenBMC 與 Linux 嵌入式基礎
1. 熟悉 **Yocto / BitBake** 編譯流程、Recipe 客製化與 QEMU 模擬環境。
2. 熟練 **Device Tree（DTS）** 撰寫（I2C/I3C/GPIO/SPI/ADC/PWM）。
3. 掌握 **C++20 / Coroutines / Boost.Asio**（`bmcweb` 與新一代 OpenBMC daemon 大量使用）與 **D-Bus (`sdbusplus`)**。

### 階段二：精通現代管理協定堆疊
1. 讀懂 DMTF 規範：**MCTP Base (DSP0236)**、**PLDM Base/Monitor/FWUP (DSP0240/0248/0267)**、**SPDM (DSP0274)**、**Redfish (DSP0266)**。
2. 實作或追蹤 OpenBMC 中的 `mctpd`、`pldmd`、`bmcweb` 原始碼。
3. 了解 **I3C** 與 **PCIe VDM** 的硬體波形與除錯方式（邏輯分析儀 / 協定分析儀）。

### 階段三：深入 NVIDIA AI 伺服器與機櫃級架構
1. 研究 **OpenBMC 上游的 NVIDIA 程式碼**（如 `meta-nvidia`、NVIDIA 機台 Device Tree、`bmcweb` 的 NVIDIA/GPU Redfish 擴充）。
2. 熟悉 **OCP DC-SCM 2.0**、**MGX 架構規範** 與 **Redfish GPU Management Profile**。
3. 了解機櫃級的液冷安全聯鎖、ERoT 開機流程與 Power Sequencing 除錯技巧。

---

## 參考標準與開源資源

- [OpenBMC GitHub](https://github.com/openbmc/openbmc)
- [DMTF Redfish / MCTP / PLDM / SPDM Specifications](https://www.dmtf.org/standards)
- [Open Compute Project (OCP) Hardware Management](https://www.opencompute.org/projects/hardware-management)
- [NVIDIA Developer - MGX & Rack-Scale Architecture](https://developer.nvidia.com/)
