# 机械革命 无界 14+（Ryzen 7 7840HS / Radeon 780M）— macOS Tahoe 26.6.2 OpenCore EFI

[MECHREVO WUJIE 14+] Ryzen 7 7840HS · Radeon 780M (1002:15bf) · 16 GB LPDDR5 · 2880×1800@120Hz
macOS Tahoe 26.6.2 (25G83) · OpenCore 1.0.9 · SMBIOS `MacBookPro16,2`

![macOS 系统信息（MacBookPro16,2 / Radeon 780M / Tahoe 26.6.2）](docs/screenshot-macos.png)

本仓库整理并公开 **机械革命 无界 14+（7840HS / 780M / RZ608）** 在 **macOS Tahoe 26.6.2** 上实测可用的 OpenCore 配置与说明：
去敏后的 `EFI/`（`BOOT/` + `OC/`，config 三码为占位符）、硬件档案与升级记录。**二进制整包见 [Releases](../../releases) 附件。**

> **2026-12-27 更新（v2.0.0）**：内核驱动升级到 `PhxBringup` **Build 74**，新增 `PhxS0ix 21.5.0`、`PhxCPPC 1.0.3`、`SSDT-DEEPIDLE.aml`；用户态 Metal 切换到零 Vulkan 的 `PhxNativeMetal`（M10B v36）；VCN 4.0.2 全格式硬编解已部署；内部 Windows ESP 已同步该最终版 EFI。详见 [docs/2026-12-27-upgrade.md](docs/2026-12-27-upgrade.md)。
>
> **2026-12-28 更新（v2.1.0）**：`boot-args` 追加 `-mtkbtanybuild`（修复 iPhone 看不到 Mac 的隔空投送）；BIOS UMA Frame Buffer 由 4G 调回 512M（不改 EFI，可用内存多约 5.5GB）。详见 [docs/2026-12-28-update.md](docs/2026-12-28-update.md)。

---

## 核心实测状态（无界 14+ · macOS 26.6.2）

| 功能 | 组件 | 实机状态 |
|---|---|---|
| 显卡加速 Metal 3 / 2880×1800 120Hz | `PhxBringup` **Build 74**（EFI）+ `PhxAccel` + `PhxNativeMetal`（系统卷） | ✅ Metal 3；内屏 2880×1800、HiDPI 1440×900@120Hz |
| 原生 Metal（零 Vulkan） | `PhxNativeMetal` **M10B v36**（系统卷 `NVMTLDriver.bundle`，可 `switch_metal_driver.sh` A/B 切换） | ✅ 已激活 + WindowServer opt-in；原厂 RADV 保留可秒切 |
| 视频硬解 / 硬编 | VCN 4.0.2 全套（`PhxVADriver` / `AMDRadeonVADriver2` / `PhxAV1VideoDecoder` + `vcn_4_0_2.bin`，系统卷） | ✅ H.264 / HEVC 8·10-bit / VP9 / AV1；`debug.phxvcn=1`、`debug.phx_av1_cap=1` |
| 电源 / 深度睡眠 | `PhxS0ix.kext` **21.5.0** + `PhxCPPC.kext` **1.0.3** + `SSDT-DEEPIDLE.aml`（EFI）+ 系统卷守护 | ✅ 已启用（配合 `local.phxs0ixd` / `local.phxcppcd`） |
| Wi-Fi | `MtkWirelessWifi` 1.1.3（RZ608 `14c3:0608`） | ✅ 正常上网 |
| 蓝牙 | `MtkWirelessBT` 1.1.3 + `BlueToolFixup`（boot-arg `-mtkbtanybuild`） | ✅ 正常 |
| 隔空投送（AirDrop） | `MtkWirelessWifi` + `MtkWirelessBT`（`-mtkbtanybuild`） | ✅ 实测可用（RZ608） |
| 音频 | `SimpleHDA` 1.0.3（通用模式 `-shdavd`）+ `DisableLinkeditJettison=true` | ✅ 内置扬声器/耳机输出 |
| 电池 | `SMCBatteryManager` + `ECEnabler` | ✅ 电量/健康正常读数 |
| 亮度键 | `BrightnessKeys` | ✅ Fn 亮度键可用 |
| 触控板 | `VoodooI2C` 系（`093A:0255` @ `AMDI0010`） | ✅ 多指手势正常 |
| 键盘 / USB | `VoodooPS2Controller`+`VoodooPS2Keyboard`、`USBToolBox`+`UTBDefault`、`XhciNudge` | ✅ 键盘正常；**USB 全部接口可用** |
| 环境光 / 键盘背光 | `SMCLightSensor`、`NMKbdBacklight` | ⚠ 条目已启用但未 attach（不影响其它功能） |
| 外接显示输出 | — | 未完整验证 |

> 说明：EFI 只负责引导与内核侧 kext（`PhxBringup` / `PhxS0ix` / `PhxCPPC` 等）。`PhxAccel`、`PhxNativeMetal`、VCN 三件套、`/Users/Shared/gpu` 运行时属于 **macOS 系统卷（APFS）**，需按参考项目另行安装/部署；Windows 侧不能也不需修改它们。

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
├── docs/
│   ├── screenshot-macos.png       # 实机截图（系统信息）
│   ├── 2026-12-27-upgrade.md      # 2026-12-27 驱动/EFI 升级记录
│   └── 2026-12-28-update.md       # 2026-12-28 更新记录（-mtkbtanybuild / BIOS UMA 512M）
├── hardware-profile/
│   └── wujie14plus.md             # 硬件档案（无个人数据）
├── EFI/                           # 与 2026-12-27 实机一致的 OpenCore EFI（config 已去敏）
│   ├── BOOT/                      # BOOTx64.efi（OpenCore 引导器）
│   └── OC/                        # OpenCore.efi / config.plist / ACPI(9) / Drivers(5) / Kexts(24 包) / Resources
└── (Releases 附件) WUJIE14PLUS-macOS-Tahoe-EFI-20261227.zip
                                   # 完整 EFI 目录压缩包
```

## 使用前须知与免责声明（必读）

1. **三码（SMBIOS）必须自己填**：本仓库 `EFI/OC/config.plist` 的 `PlatformInfo > Generic` 已脱敏：
   `SystemSerialNumber=REPLACE-WITH-GENSMBIOS-SERIAL`、`MLB=REPLACE-WITH-GENSMBIOS-MLB`、
   `SystemUUID=00000000-...`、`ROM=000000000000`。请用
   [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) 生成 `MacBookPro16,2` 的 SN + MLB / UUID，
   `ROM` 填有线/无线网卡 MAC（6 字节）；**不要把真实三码提交回仓库**。
2. 仅个人学习/研究用途；刷写 EFI 有风险，请先备份当前能启动的 EFI 与数据。
3. 第三方 kext 各自遵循其上游许可证（见 `NOTICE`）；本仓库不放宽/不更改任何第三方授权。
4. 硬件/固件差异（BIOS 版本、CPU 步进等）可能导致不适用，需自行核对并按需调整。

## 关键配置摘要（`EFI/OC/config.plist`）

- **boot-args**：
  `-v debug=0x100 keepsyms=1 amfi=0x80 amfi_get_out_of_my_way=0x1 -amfipassbeta phxdebug=1 ipc_control_port_options=0 xhcinudge=1 revpatch=sbvmm -shdavd -mtkbtanybuild`
- `csr-active-config = 7F080000`；`SecureBootModel = Disabled`；`Booter>Quirks>DisableVariableWrite = true`
- `Kernel>Quirks>DisableLinkeditJettison = true`（SimpleHDA 需要）
- `UEFI>Output>Resolution = 2880x1800`（无 GPU / 排障时可降到 1280x720 减轻渲染负担）
- `Misc>Boot`: `ShowPicker=true`、`Timeout=5`、`PickerMode=External`（OpenCanopy）；
  `AllowSetDefault=true`（菜单里 Ctrl+Enter 设默认启动项）、`RequestBootVarRouting=true`
- `DeviceProperties` 为空（`-shdavd` 通用模式不需要 layout-id）
- NVRAM 保留了 `phxfb-boot`（nullarc GPU 武装标记；未安装用户态 GPU 驱动时可忽略）
- **ACPI 9 张**：`SSDT-ALS0 / EC / PLUG-ALT / PNLF / USB-Reset / USBX / XOSI / ALIBFix / DEEPIDLE`
- Drivers 5 个：`apfs_aligned / HfsPlus / OpenCanopy / OpenRuntime / ResetNvramEntry`
- `Misc>Debug>ApplePanic=true`；`Kernel>Emulate>DummyPowerManagement=true`；`ScanPolicy=0`

## 已启用 kext（28 条）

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
| **PhxBringup** | **Build 74** | 780M 引导 / GPU 内核（EFI 侧） |
| **PhxS0ix** | **21.5.0** | 真硬件 S0i3 深度睡眠内核组件 |
| **PhxCPPC** | **1.0.3** | Zen 4 CPPC / 电池冷启防锁频 |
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

仓库中只带被引用的 24 个 kext 包 + 9 张 ACPI；未启用的可选件（`AMDRadeonRDNA3` / `ForgedInvariant` / `SimpleMtkBtFw`）与其配置条目已从发布版移除（需要时可从上游/旧 Release v1.0.0 取回）。

## ⚠ 已知坑（务必看）

1. **两个 `VoodooInput.kext` 同 Bundle ID**：`VoodooPS2Controller.kext/Contents/PlugIns/VoodooInput.kext` 与
   `VoodooI2C.kext/Contents/PlugIns/VoodooInput.kext` 均为 `me.kishorprins.VoodooInput`。
   同时启用会导致开机约 0.5 秒内核 panic（`OSKext::addKextsFromKextCollection → OSKext::free → vm_map_delete`）。
   → 只启用 **VoodooI2C 的那个 VoodooInput**，并关闭 `VoodooPS2` 的 `VoodooInput`、`VoodooPS2Mouse`、`VoodooPS2Trackpad`。
2. **`PhxBringup.kext` 匹配 ID**：上游 v0.4.0-alpha 发行包 `Info.plist` 只写了 `0x19001002`（8845HS），
   7840HS 的 `0x15bf1002` 匹配不上会报 `NMXAccel did not start`。本包已改为
   `0x19001002 0x15bf1002 0x15c81002 0x164e1002`（与上游 main 分支一致）。
3. **GPU 用户态不在 EFI 里**：EFI 只带内核/引导 kext（`PhxBringup`/`PhxS0ix`/`PhxCPPC` + `SSDT-DEEPIDLE`）；
   完整的 Metal 加速、`PhxNativeMetal`、VCN 4.0.2、S0i3 守护（`/Users/Shared/gpu`）需要按参考项目
   [lhdswl/mechrevo-wujie14-macos-tahoe](https://github.com/lhdswl/mechrevo-wujie14-macos-tahoe) 与
   [luuumi-dev/nullarc](https://github.com/luuumi-dev/nullarc) 在 macOS 侧部署。
4. `SimpleHDA` 依赖 `-shdavd` 与 `DisableLinkeditJettison=true`，两者缺一会无声或加载失败。
5. 环境光 / 键盘背光两个 kext 已启用但本机未 attach（未解决，不影响其它功能）。
6. **三枚 VideoToolbox 插件权限须 755**（`PhxVADriver.bundle` / `AMDRadeonVADriver2.bundle` /
   `PhxAV1VideoDecoder.bundle`）；重跑安装脚本后注意 `sudo chmod -R a+rX` 校正，否则视频会绿屏/卡顿。

## 安装使用

1. 下载 Releases 里的 `WUJIE14PLUS-macOS-Tahoe-EFI-20261227.zip`，解压出 `EFI/`；
2. 按上文生成三码，替换 `EFI/OC/config.plist` 里 `PlatformInfo > Generic` 的 4 个占位字段；
3. 拷贝到 U 盘或内置盘 ESP 的 `EFI/`（与 Windows 共用 ESP 时只新建 `EFI/OC`，添加指向 `\EFI\OC\OpenCore.efi` 或 `\EFI\OC\BOOTx64.efi` 的启动项，不要覆盖 `EFI/Microsoft` 与原有 `EFI/BOOT`）；
4. BIOS：关闭 Secure Boot / CSM，UEFI 启动；首次建议保留 `-v`。
5. 若要把 EFI 写进 Windows 盘的 EFI 分区（脱离 U 盘启动）：本仓库 `EFI/OC/BOOTx64.efi` 是 OpenCore 引导器，
   把固件启动项指向 `\EFI\OC\BOOTx64.efi` 即可（部分 AMI 固件不直接引导 `OpenCore.efi`）。

## 更新记录

- **2026-12-28（v2.1.0）**：`boot-args` 追加 `-mtkbtanybuild`——修复 iPhone 看不到 Mac 的隔空投送（`MtkWirelessBT` 在 26.6.2 / 25G83 上按未知构建启用字节补丁）；BIOS UMA Frame Buffer 4G→512M（不改 EFI，kernel_task 8892→3317 MB、wired 9.49→3.91 GB、空闲 26%→75%，多约 5.5 GB 可用内存）；详见 `docs/2026-12-28-update.md`。
- **2026-12-27（v2.0.0）**：
  - 内核：`PhxBringup` **Build 74**、`PhxAccel` 0.1、`AuxKC` 更新；
  - 新增 `PhxS0ix` 21.5.0、`PhxCPPC` 1.0.3、`SSDT-DEEPIDLE.aml`（启用 kext 28 个、ACPI 9 张）；
  - 用户态 Metal：`PhxNativeMetal` M10B v36（零 Vulkan）激活 + WindowServer opt-in；
  - VCN 4.0.2 全格式硬编解（H.264/HEVC/VP9/AV1）部署并实测；
  - 内部 Windows ESP 同步最终版 EFI（精简 21.8 MB，config 去敏后入仓）；去掉 3 个未启用可选件与旧 config 备份；
  - 新增实机截图 `docs/screenshot-macos.png` 与升级记录 `docs/2026-12-27-upgrade.md`。
- **2026-12-26（v1.0.0）**：首个公开版本——26 个 kext 全功能配置（触控板 VoodooI2C、电池+ECEnabler、亮度键、Wi-Fi/蓝牙、SimpleHDA 音频、PhxBringup GPU 引导、隔空投送、USB 全接口）；去敏 config；README / NOTICE / LICENSE。

## 参考项目与致谢

本项目能跑起来离不开这些开源项目的作者与维护者，特别感谢：

- **[lhdswl/mechrevo-wujie14-macos-tahoe](https://github.com/lhdswl/mechrevo-wujie14-macos-tahoe)** —— 同机型（无界 14 / 7840HS / 780M）的整套 macOS Tahoe 驱动与工具链，**本机 2026-12-27 的全部驱动升级（PhxBringup B74 / PhxS0ix / PhxCPPC / PhxNativeMetal / VCN 4.0.2 / WujieBar / 各类部署脚本）均来自该仓库**，本文档的很多经验（红线、坑位、验证方法）也直接来自它；
- **[luuumi-dev/nullarc](https://github.com/luuumi-dev/nullarc)**、**[QiRanChenk/nullarc](https://github.com/QiRanChenk/nullarc)**、**[nullmoth/nvidia-macos-driver](https://github.com/nullmoth/nvidia-macos-driver)** —— PhxGPU / nullarc 驱动体系的上游；
- **[Acidanthera](https://github.com/acidanthera)** —— OpenCore、Lilu、VirtualSMC、RestrictEvents、NVMeFix、AMFIPass、BlueToolFixup、BrightnessKeys 等；
- **[Dino-VN/MtkWireless](https://github.com/Dino-VN/MtkWireless)** —— RZ608 Wi-Fi / 蓝牙；
- **[laobamac/SimpleHDA](https://github.com/laobamac/SimpleHDA)** —— Tahoe 音频（`-shdavd` 通用模式）；
- **[VoodooI2C](https://github.com/VoodooI2C/VoodooI2C)**、**[USBToolBox](https://github.com/USBToolBox/kext)**、**[ECEnabler](https://github.com/1Revenger1/ECEnabler)**、**[corpnewt/GenSMBIOS](https://github.com/corpnewt/GenSMBIOS)**；
- 以及所有提交 issue / PR / 测试反馈的社区用户。

本仓库的文档与自有配置以 MIT 发布（见 `LICENSE`）；第三方 kext / 二进制按各自上游许可证（见 `NOTICE`）。
