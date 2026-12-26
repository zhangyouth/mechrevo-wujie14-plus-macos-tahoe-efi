# 机械革命 无界 14+（MECHREVO WUJIE 14+）— 硬件档案

> 仅硬件规格，不含序列号/MAC 等个人标识。

| 项目 | 规格 |
|---|---|
| 机型 | MECHREVO WUJIE 14+ |
| BIOS | American Megatrends（见本机实际） |
| CPU | AMD Ryzen 7 7840HS（Zen 4 / Phoenix，8C/16T） |
| 核显 | AMD Radeon 780M（PCI `1002:15bf`，12 CU） |
| 独显 | 无 |
| 内存 | 16 GB LPDDR5-6400（板载） |
| 存储 | NVMe SSD（macOS 盘 APFS，Windows 盘另置） |
| 内屏 | 14" eDP 2880×1800 @ 120 Hz |
| 无线 / 蓝牙 | AMD RZ608（MediaTek MT7921K，PCI `14c3:0608`） |
| 声卡 | Senary SN6140（`14F1:1F87`） |
| 触控板 | I2C HID `093A:0255`（控制器 `AMDI0010`） |
| 键盘 | PS/2 |

## macOS 侧对应

- 系统：macOS Tahoe 26.6.2（Build `25G83`，Darwin 25.6.0，x86_64）
- 引导：OpenCore 1.0.9，SMBIOS `MacBookPro16,2`
- 显示：内屏 2880×1800@120Hz；HiDPI 1440×900@120Hz
- GPU 加速：Metal 3（EFI 侧 `PhxBringup.kext`；用户态 `PhxAccel` / `NVMTLDriver` 需另行安装）
- Wi-Fi：`en0`（RZ608，`MtkWirelessWifi` 1.1.3）
- 蓝牙：`MtkWirelessBT` 1.1.3 + `BlueToolFixup`
- 音频：内置扬声器（`SimpleHDA` 1.0.3 通用模式 `-shdavd`）
- 电池：`SMCBatteryManager` + `ECEnabler`
- 触控板：`VoodooI2C` + `VoodooI2CHID`（多指手势）
- USB：全部接口可用（`USBToolBox` + `UTBDefault` + `XhciNudge`）
- 隔空投送：可用（AirDrop，RZ608 + `MtkWirelessWifi` / `MtkWirelessBT`）
