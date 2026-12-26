# 机械革命 无界 14+（Ryzen 7 7840HS / Radeon 780M）— macOS Tahoe 26.6.2 OpenCore EFI

[MECHREVO WUJIE 14+] Ryzen 7 7840HS · Radeon 780M (1002:15bf) · 16 GB LPDDR5 · 2880×1800@120Hz
macOS Tahoe 26.6.2 (25G83) · OpenCore 1.0.9 · SMBIOS `MacBookPro16,2`

本仓库整理并公开 **机械革命 无界 14+（7840HS / 780M / RZ608）** 在 **macOS Tahoe 26.6.2** 上实测可用的 OpenCore 配置：
去敏后的 `EFI/OC/config.plist`、硬件档案、中文说明。**二进制整包（EFI 目录 zip）见 [Releases](../../releases) 附件。**

---

## 核心实测状态（无界 14+ · macOS 26.6.2）

| 功能 | 组件 | 实机状态 |
|---|---|---|
| 显卡加速 Metal 3 / 2880×1800 120Hz | `PhxBringup`（EFI）+ 用户态 `PhxAccel` / `NVMTLDriver`（另装，不在 EFI 内） | ✅ Metal 3；内屏 2880×1800、HiDPI 1440×900@120Hz |
| Wi-Fi | `MtkWirelessWifi` 1.1.3（RZ608 `14c3:0608`） | ✅ 正常上网 |
| 蓝牙 | `MtkWirelessBT` 1.1.3 + `BlueToolFixup` | ✅ 正常 |
| 音频 | `SimpleHDA` 1.0.3（通用模式 `-shdavd`）+ `DisableLinkeditJettison=true` | ✅ 内置扬声器/耳机输出 |
| 电池 | `SMCBatteryManager` + `ECEnabler` | ✅ 电量/健康正常读数 |
| 亮度键 | `BrightnessKeys` | ✅ Fn 亮度键可用 |
| 触控板 | `VoodooI2C` 系（`093A:0255` @ `AMDI0010`） | ✅ 多指手势正常 |
| 键盘 / USB 鼠标 | `VoodooPS2Controller`+`VoodooPS2Keyboard`、`USBToolBox`+`UTBDefault`、`XhciNudge` | ✅ 正常 |
| USB 全部接口 | `USBToolBox` + `UTBDefault` + `XhciNudge` | ✅ 实机所有 USB 接口均可用（U 盘/键鼠/手机等） |
| 隔空投送（AirDrop） | `MtkWirelessWifi` + `MtkWirelessBT` | ✅ 实测可用（RZ608） |
| 环境光 / 键盘背光 | `SMCLightSensor`、`NMKbdBacklight` | ⚠ 条目已启用但未 attach（不影响其它功能） |
| 外接显示输出 / 休眠等 | — | 未完整验证 |

## 硬件与系统配置

| 项目 | 规格 |
|---|---|
| 机型 | 机械革命 无界 14+（MECHREVO WUJIE 14+） |
| CPU | AMD Ryzen 7 7840HS（Zen 4 / Phoenix，8C/16T） |
| 核显 | AMD Radeon 780M（`1002:15bf`，12 CU） |
| 内存 | 16 GB LPDDR5-6400 |
| 内屏 | 14" eDP 2880×1800 @ 120 Hz |
| 无线 / 蓝牙 | AMD RZ608（MediaTek MT7921K，`14c3:0608`） |
| 声卡 | Senary SN6140（`14F1:1F87`） |
| 触控板 | I2C HID `093A:0255`（`AMDI0010`） |
| 键盘 | PS/2 |
| 系统 | macOS Tahoe 26.6.2（`25G83`，Darwin 25.6.0，x86_64） |
| 引导 | OpenCore 1.0.9，SMBIOS `MacBookPro16,2` |

## 仓库目录

```
.
├── README.md                      # 本文件
├── LICENSE                        # 本仓库文档/配置的许可（MIT）
├── NOTICE                         # 第三方组件与归属（各组件遵循其上游许可）
├── hardware-profile/
│   └── wujie14plus.md                 # 硬件档案（无个人数据）
├── EFI/OC/config.plist            # 去敏配置（可直接对照 / 覆盖你生成三码后的版本）
└── (Releases 附件) WUJIE14-macOS-Tahoe-EFI-20261226.zip
                                   # 完整 EFI 目录（BOOT + OC：ACPI/Drivers/Kexts/Resources）
```

## 使用前须知与免责声明（必读）

1. **三码（SMBIOS）必须自己填**：本仓库 `config.plist` 中 `PlatformInfo > Generic` 已脱敏：
   `SystemSerialNumber=REPLACE-WITH-GENSMBIOS-SERIAL`、`MLB=REPLACE-WITH-GENSMBIOS-MLB`、
   `SystemUUID=00000000-...`、`ROM=000000000000`。请用
   [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) 生成 `MacBookPro16,2` 的 SN + MLB / UUID，
   `ROM` 填有线/无线网卡 MAC（6 字节）；**不要把真实三码提交回仓库**。
2. 仅个人学习/研究用途；刷写 EFI 有风险，请先备份当前能启动的 EFI 与数据。
3. 第三方 kext 各自遵循其上游许可证（见 `NOTICE`）；本仓库不放宽/不更改任何第三方授权。
4. 硬件/固件差异（BIOS 版本、CPU 步进等）可能导致不适用，需自行核对并按需调整。

## 关键配置摘要（`EFI/OC/config.plist`）

- **boot-args**：
  `-v debug=0x100 keepsyms=1 amfi=0x80 amfi_get_out_of_my_way=0x1 -amfipassbeta phxdebug=1 ipc_control_port_options=0 xhcinudge=1 revpatch=sbvmm -shdavd`
- `csr-active-config = 7F080000`；`SecureBootModel = Disabled`；`Booter>Quirks>DisableVariableWrite = true`
- `Kernel>Quirks>DisableLinkeditJettison = true`（SimpleHDA 需要）
- `UEFI>Output>Resolution = 2880x1800`（无 GPU / 排障时可降到 1280x720 减轻渲染负担）
- `Misc>Boot`: `ShowPicker=true`、`Timeout=5`、`PickerMode=External`（OpenCanopy）；
  `AllowSetDefault=true`（菜单里 Ctrl+Enter 设默认启动项）、`RequestBootVarRouting=true`
- `DeviceProperties` 为空（`-shdavd` 通用模式不需要 layout-id）
- NVRAM 保留了 `phxfb-boot`（nullarc GPU 武装标记；未安装用户态 GPU 驱动时可忽略）
- ACPI 8 张：`SSDT-ALS0 / EC / PLUG-ALT / PNLF / USB-Reset / USBX / XOSI / ALIBFix`
- Drivers 5 个：`apfs_aligned / HfsPlus / OpenCanopy / OpenRuntime / ResetNvramEntry`

## 已启用 kext（26 条）

| kext | 版本 | 作用 |
|---|---|---|
| Lilu | 1.7.3 | 内核补丁引擎 |
| VirtualSMC | 1.3.9 | SMC 模拟 |
| AppleMCEReporterDisabler | 1.2 | 关闭 MCE Reporter |
| RestrictEvents | 1.1.7 | 事件拦截（`revpatch=sbvmm`） |
| NVMeFix | 1.1.4 | NVMe 电源管理 |
| USBToolBox + UTBDefault | 1.2.0 / 1.0 | USB 端口映射 |
| VoodooPS2Controller + VoodooPS2Keyboard | 2.3.8 | PS/2 键盘 |
| AMFIPass | 1.4.1 | 配合 `amfi=0x80` |
| PhxBringup | 1.0.0 | 780M 引导（EFI 侧） |
| XhciNudge | 1.0.0 | AMD XHCI 输入延迟修复 |
| BlueToolFixup | 2.7.3 | 非 Apple 蓝牙支持 |
| MtkWirelessWifi | 1.1.3 | RZ608 Wi-Fi |
| MtkWirelessBT | 1.1.3 | RZ608 蓝牙 |
| BrightnessKeys | 1.0.4 | 亮度键 |
| SMCBatteryManager | 1.3.9 | 电池 |
| ECEnabler | 1.0.6 | EC 字段（配电池） |
| SMCLightSensor | 1.3.9 | 环境光（启用未 attach） |
| NMKbdBacklight | 1.0.0 | 键盘背光（启用未 attach） |
| VoodooI2C + VoodooI2CServices + VoodooGPIO + VoodooInput + VoodooI2CHID | 2.9.1 | I2C 触控板 |

包内另带但**关闭**的：`AMDRadeonRDNA3.kext`（24MB 实验显卡，备选）、`ForgedInvariant.kext`、`SimpleMtkBtFw.kext`（旧蓝牙固件，与 MtkWirelessBT 冲突勿开）、`VoodooPS2` 的 `VoodooInput/VoodooPS2Mouse/VoodooPS2Trackpad` 插件。

## ⚠ 已知坑（务必看）

1. **两个 `VoodooInput.kext` 同 Bundle ID**：`VoodooPS2Controller.kext/Contents/PlugIns/VoodooInput.kext` 与
   `VoodooI2C.kext/Contents/PlugIns/VoodooInput.kext` 均为 `me.kishorprins.VoodooInput`。
   同时启用会导致开机约 0.5 秒内核 panic（`OSKext::addKextsFromKextCollection → OSKext::free → vm_map_delete`）。
   → 只启用 **VoodooI2C 的那个 VoodooInput**，并关闭 `VoodooPS2` 的 `VoodooInput`、`VoodooPS2Mouse`、`VoodooPS2Trackpad`。
2. **`PhxBringup.kext` 匹配 ID**：上游 v0.4.0-alpha 发行包 `Info.plist` 只写了 `0x19001002`（8845HS），
   7840HS 的 `0x15bf1002` 匹配不上会报 `NMXAccel did not start`。本包已改为
   `0x19001002 0x15bf1002 0x15c81002 0x164e1002`（与上游 main 分支一致）。
3. **GPU 用户态不在 EFI 里**：EFI 只带 `PhxBringup.kext`；完整 Metal 加速需要另行安装
   `PhxAccel.kext`（进 Auxiliary Kernel Collection）、`NVMTLDriver.bundle`/`nvmtl`、`/Users/Shared/gpu` 等
   （参考 [luuumi-dev/nullarc](https://github.com/luuumi-dev/nullarc)）。未装时系统走固件帧缓冲（可用但慢）。
4. `SimpleHDA` 依赖 `-shdavd` 与 `DisableLinkeditJettison=true`，两者缺一会无声或加载失败。
5. 环境光 / 键盘背光两个 kext 已启用但本机未 attach（未解决，不影响其它功能）。

## 安装使用

1. 下载 Releases 里的 `WUJIE14-macOS-Tahoe-EFI-20261226.zip`，解压出 `EFI/`；
2. 按上文生成三码，替换 `EFI/OC/config.plist` 里 `PlatformInfo > Generic` 的 4 个占位字段；
3. 拷贝到 U 盘或内置盘 ESP 的 `EFI/`（与 Windows 共用 ESP 时只新建 `EFI/OC`，添加指向 `\EFI\OC\OpenCore.efi` 的启动项，不要覆盖 `EFI/Microsoft` 与原有 `EFI/BOOT`）；
4. BIOS：关闭 Secure Boot / CSM，UEFI 启动；首次建议保留 `-v`。

## 更新记录

- **2026-12-26**：首个公开版本（v1.0.0）——26 个 kext 全功能配置；触控板（VoodooI2C）、电池+ECEnabler、亮度键、Wi-Fi/蓝牙、SimpleHDA 音频、PhxBringup GPU 引导；去敏 config；README / NOTICE / LICENSE。

## 致谢与许可

- [Acidanthera](https://github.com/acidanthera)：OpenCore、Lilu、VirtualSMC、RestrictEvents、NVMeFix、AMFIPass、AppleALC、BlueToolFixup
- [Dino-VN/MtkWireless](https://github.com/Dino-VN/MtkWireless)：RZ608 Wi-Fi / 蓝牙
- [laobamac/SimpleHDA](https://github.com/laobamac/SimpleHDA)：Tahoe 音频
- [VoodooI2C](https://github.com/VoodooI2C/VoodooI2C)、[USBToolBox](https://github.com/USBToolBox/kext)、[ECEnabler](https://github.com/1Revenger1/ECEnabler)、[BrightnessKeys](https://github.com/acidanthera/BrightnessKeys)
- [luuumi-dev/nullarc](https://github.com/luuumi-dev/nullarc)：PhxBringup / PhxAccel
- 本仓库文档与配置以 MIT 发布（见 `LICENSE`）；第三方 kext 与二进制按各自上游许可证（见 `NOTICE`）。
