# 02. AST2700 Device Tree (DTS) 撰寫與硬體 Bring-up 實戰

NVIDIA Vera Rubin 平台大幅導入 **ASPEED AST2700（G7 世代，64-bit ARM Cortex-A35 四核）** 作為 BMC SoC。從 AST2600（32-bit ARMv7）升級到 AST2700（64-bit ARMv8）後，Device Tree 的路徑、位址寬度與高速介面（特別是 **I3C** 與 **PCIe**）都有顯著差異。

---

## 1. AST2600 vs AST2700 在 DTS 上的核心差異

| 項目 | AST2600 (G6) | AST2700 (G7) |
| :--- | :--- | :--- |
| **架構與 DTS 路徑** | `arch/arm/boot/dts/aspeed/` | `arch/arm64/boot/dts/aspeed/` |
| **基底 DTSI** | `aspeed-g6.dtsi` | `aspeed-g7.dtsi`（含 CPU/SoC 拆檔） |
| **Address / Size Cells** | 32-bit (`<1>`) | Root 層為 **64-bit (`<2>`)** |
| **I2C 控制器** | 新舊兩版模式切換 | 全面採用新版暫存器與 DMA/Pool 模式 |
| **I3C 控制器** | 6 組（早期穩定度較受限） | 大幅強化（多組高速 I3C，支援 DDR5 SPD / MCTP over I3C） |
| **擴充介面** | 傳統 GPIO / LPC | 支援 **LTPI**（符合 OCP DC-SCM 2.0 規格） |

---

## 2. Vera Rubin 風格 Board DTS 撰寫範例

在 OpenBMC 中，開發板專屬檔案通常位於 `arch/arm64/boot/dts/aspeed/aspeed-bmc-nvidia-<platform>.dts`，並在 Yocto 的 Machine Config（`KERNEL_DEVICETREE`）中指定。

### 2.1 基礎骨架與記憶體配置
```dts
// SPDX-License-Identifier: GPL-2.0-or-later
/dts-v1/;

#include "aspeed-g7.dtsi"
#include <dt-bindings/gpio/aspeed-gpio.h>
#include <dt-bindings/i2c/i2c.h>

/ {
    model = "NVIDIA Vera Rubin Compute Tray BMC (Example)";
    compatible = "nvidia,vr-compute-bmc", "aspeed,ast2700";

    chosen {
        stdout-path = "serial12:115200n8";
    };

    memory@400000000 {
        device_type = "memory";
        /* AST2700 64-bit DDR5 記憶體位址（依實際板子容量調整，例：2GB） */
        reg = <0x4 0x00000000 0x0 0x80000000>;
    };

    aliases {
        serial0 = &uart0;
        serial12 = &uart12;
        i2c0 = &i2c0;
        i2c1 = &i2c1;
    };
};
```

### 2.2 啟用 I2C、I2C Mux 與感測器 / EEPROM / CPLD
在 Vera Rubin 平台上，I2C 依然用於讀取 Board FRU EEPROM、監控 VR/HSC（Hot Swap Controller）、漏液感測器與 CPLD：

```dts
&i2c0 {
    status = "okay";
    clock-frequency = <400000>; // 400kHz Fast-Mode

    /* 板端 FRU EEPROM，供 Entity Manager 動態辨識硬體組態 */
    eeprom@50 {
        compatible = "atmel,24c256";
        reg = <0x50>;
        pagesize = <64>;
    };

    /* 漏液感測器或板端溫度感測器 */
    tmp75@48 {
        compatible = "ti,tmp75";
        reg = <0x48>;
    };
};

&i2c1 {
    status = "okay";
    clock-frequency = <400000>;
    multi-master; // 若 Bus 上有其他 Master（如 ERoT 或 CPLD）務必加上

    /* PCA9548 8-channel I2C Mux */
    i2c-mux@70 {
        compatible = "nxp,pca9548";
        #address-cells = <1>;
        #size-cells = <0>;
        reg = <0x70>;
        i2c-mux-idle-disconnect; // 重要！閒置時斷開下游通道，避免位址衝突或 Bus Hang 擴散

        i2c1mux0ch0: i2c@0 {
            #address-cells = <1>;
            #size-cells = <0>;
            reg = <0>;

            /* 例如：PMBus VR / HSC 監控晶片 */
            hsc@40 {
                compatible = "ti,lm25066";
                reg = <0x40>;
            };
        };
    };
};
```

### 2.3 啟用 I3C（用於 MCTP over I3C 與高速裝置管理）
I3C 在 Vera Rubin 中非常關鍵，用於連接 Vera CPU、ERoT 或高速感測器：

```dts
&i3c0 {
    status = "okay";
    /* Push-Pull 頻率 12.5MHz，Open-Drain 頻率 1MHz（依實際走線訊號完整性調整） */
    i3c-scl-hz = <12500000>;
    i2c-scl-hz = <1000000>;

    /* 若需要啟用 MCTP over I3C Target/Controller 支援 */
    mctp-controller;

    /* 範例：掛載固定 Provisioned ID (PID) 的 I3C 裝置
     * reg 格式：<static_addr pid_hi pid_lo>
     */
    device@0,123456789abc {
        reg = <0x0 0x1234 0x56789abc>;
        assigned-address = <0x0a>;
    };
};
```

> **Bring-up 實戰提醒**：初期新板子（EVT）走線若還沒調好 SI（Signal Integrity），I3C 跑 12.5MHz 常會出現 NACK 或 CRC Error。建議 Bring-up 第一步先將 `i3c-scl-hz` 降到 `4000000`（4MHz）甚至 `1000000` 確認 DAA（動態位址分配）成功後，再用示波器量波形逐步拉高頻率。

### 2.4 GPIO 命名（`gpio-line-names`）
OpenBMC 的 `x86-power-control` / `phosphor-state-manager` 與 `phosphor-gpio-monitor` 都是透過 **Line Name**（而非硬編碼 Pin Number）來存取 GPIO，因此 `gpio-line-names` 必須與原理圖（Schematic）完全對齊：

```dts
&gpio0 {
    status = "okay";
    gpio-line-names =
        /* A0-A7 */ "BMC_READY", "POWER_OUT", "RESET_OUT", "LEAK_DETECT_N", "", "", "", "",
        /* B0-B7 */ "EROT_RESET_N", "CPU_PGOOD", "GPU_THERM_ALERT_N", "", "", "", "", "";
};
```

### 2.5 FMC / SPI Flash 分區（Dual-Image / A-B Partition）
```dts
&fmc {
    status = "okay";
    flash@0 {
        status = "okay";
        m25p,fast-read;
        label = "bmc";
        spi-max-frequency = <50000000>;
        #include "openbmc-flash-layout-128.dtsi"
    };
};
```

---

## 3. Yocto 整合與快速編譯技巧

在修改 DTS 時，不要每次都整包重編 `obmc-phosphor-image`，可以用 BitBake 單獨編譯 Kernel 與 DTB：

```bash
# 1. 使用 devtool 將 linux-aspeed 拉到 workspace 進行修改
devtool modify linux-aspeed

# 2. 修改 workspace/sources/linux-aspeed/arch/arm64/boot/dts/aspeed/...dts 後單獨編譯 Kernel/DTB
bitbake -c compile -f linux-aspeed
bitbake -c deploy linux-aspeed

# 3. 確認沒問題後，匯出 patch 回自己的 meta-layer
devtool update-recipe linux-aspeed -a ../meta-my-vr-platform
```

---

## 4. 新板 Bring-up 必備檢查清單（Checklist）

拿到第一批 EVT 板子時，建議依序驗證以下項目：

1. **Console & U-Boot**：確認 UART12（或指定 Debug UART）有輸出、DDR5 初始化容量正確、網路 PHY（RGMII / NC-SI）可 ping 通。
2. **ERoT 開機驗證鏈**：確認 ERoT 放行 BMC Reset 的時序，以及 SPI Mux 切換是否正常。
3. **GPIO & Power Sequencing**：
   ```bash
   # 查看所有具名 GPIO 狀態
   gpioinfo
   # 讀取特定訊號（例如漏液偵測或 PGOOD）
   gpioget $(gpiofind LEAK_DETECT_N)
   ```
4. **I2C / I3C 掃描與匯流排健康度**：
   ```bash
   # 列出所有 I2C Bus（包含 Mux 展開後的虛擬 Bus）
   i2cdetect -l
   # 掃描指定 Bus 上的裝置位址
   i2cdetect -y 0
   # 檢查 I3C 控制器與探索到的裝置
   ls -l /sys/bus/i3c/devices/
   ```
5. **Hwmon 感測器確認**：
   ```bash
   # 確認 Kernel driver 是否成功 probe 並掛載到 sysfs
   grep . /sys/class/hwmon/hwmon*/name
   ```
6. **Entity Manager 匹配驗證**：確認 EEPROM FRU 讀取正常，且 `xyz.openbmc_project.EntityManager` 已根據 JSON 設定檔建立對應的 D-Bus 物件。
