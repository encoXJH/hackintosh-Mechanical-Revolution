# 机械革命旷世 X OpenCore EFI

适用于机械革命旷世 X 的 OpenCore 配置，当前内容整理自参考项目的 `Tahoe_26.7.1/Tahoe_WithDriver`，主要面向 **macOS Tahoe 26.7.1**。

> 这不是通用 EFI，仅针对特定硬件和 BIOS 配置。请勿直接用于其他机型；使用前务必备份现有 EFI，并准备可以独立启动的恢复 U 盘。

## 硬件配置

参考机器 BIOS：`N.1.08MRO07`。

| 部件 | 型号 | 说明 |
| --- | --- | --- |
| CPU | Intel Core i7-14650HX | 16 核 24 线程 |
| 独显 | NVIDIA GeForce RTX 5060 Laptop | 依赖第三方 NVIDIA 驱动，EFI 中不包含该驱动 |
| 核显 | Intel UHD Graphics | 内屏不由核显直接驱动 |
| 屏幕 | 16 英寸 2560×1600 180Hz | 显示效果取决于第三方 NVIDIA 驱动 |
| 无线网卡 | Intel Wi-Fi 6 AX201 | 使用 AirportItlwm |
| 蓝牙 | Intel Bluetooth | 使用 IntelBluetoothFirmware、IntelBTPatcher 和 BlueToolFixup |
| 有线网卡 | Motorcomm YT6801 | 进入 macOS 后安装 DriverKit 系统扩展 |
| 声卡 | Conexant CX8070 | AppleALC，`alcid=15`，配合 HPET/IRQ 修复 |
| SMBIOS | MacBookPro16,1 | 使用前请重新生成个人序列号信息 |

## 重要：NVIDIA 显卡驱动

当前配置属于 **WithDriver** 版本，已经启用 `nvfb=1 nvaccel=1 gfxrst=4` 等显卡相关参数，并配合 AMFIPass 使用。

**第三方 NVIDIA 驱动安装在 macOS 系统内，不在本仓库中。** 因此：

- 已安装并能正常使用第三方 NVIDIA 驱动的系统，可以尝试使用本 EFI。
- 尚未安装显卡驱动的全新安装环境，不建议直接使用本 EFI，否则可能黑屏或无法进入桌面。
- 全新安装请先参考原项目的 `Tahoe_NoNVDriver` 配置，完成系统和显卡驱动安装后再切换到 WithDriver。
- macOS 更新可能使第三方显卡驱动失效。更新前应确认驱动兼容性，并保留旧 EFI 和恢复启动方式。

参考项目：[zhou-hack/mechrevo-kuangshix-macos-efi](https://github.com/zhou-hack/mechrevo-kuangshix-macos-efi)

## 目录结构

```text
.
├── BOOT/                              # OpenCore 启动文件
├── OC/
│   ├── ACPI/                          # SSDT 及可编辑的 DSL 源码
│   ├── Drivers/                       # OpenCore EFI 驱动
│   ├── Kexts/                         # macOS 内核扩展
│   ├── Resources/                     # 图形启动界面资源
│   ├── Tools/                         # OpenShell
│   ├── OpenCore.efi
│   └── config.plist                   # OpenCore 主配置
└── YT6801-Installer-1.0.13-fixed.dmg  # 有线网卡安装包
```

## 使用方法

### 1. 备份并准备恢复环境

复制整个 EFI 分区作为备份，确保旧 EFI 或恢复 U 盘仍能启动。不要在没有恢复方案的情况下直接覆盖唯一可用的 EFI。

### 2. 修改 SMBIOS

使用 GenSMBIOS 为 `MacBookPro16,1` 重新生成并填写：

- `SystemSerialNumber`
- `MLB`
- `SystemUUID`
- `ROM`

不要多人共用同一组序列号。修改后如需使用 Apple 服务，请自行验证序列号状态并重新登录相关服务。

### 3. 部署 EFI

将仓库根目录中的 `BOOT` 和 `OC` 文件夹复制到 EFI 分区根目录，确保最终结构为：

```text
EFI/
├── BOOT/
└── OC/
```

从 OpenCore 启动。更换 EFI 后可在 OpenCore 启动菜单执行一次 **Reset NVRAM**，然后重新选择系统启动；平时不需要每次重置。

## 无线网络和蓝牙

当前配置包含两个 AirportItlwm，按内核版本自动选择：

| Kext | 版本 | 内核范围 |
| --- | --- | --- |
| `AirportItlwm_Sequoia.kext` | 2.3.0 | 24.2.0–24.99.99 |
| `AirportItlwm_Tahoe.kext` | 2.4.0 | 25.0.0–25.99.99 |

保留 Sequoia 无线驱动条目不代表整份 EFI 已完整适配 Sequoia，当前主要测试目标仍是 Tahoe。

这套 AirportItlwm 方案不需要额外执行 OCLP Modern Wireless 根补丁。Intel 网卡不应预期支持完整的 Apple Continuity 功能，例如隔空投送、随航和通用控制。

## YT6801 有线网卡

进入 macOS 后：

1. 打开根目录的 `YT6801-Installer-1.0.13-fixed.dmg`。
2. 运行 **YT6801 Installer 1.0.13**。
3. 按提示完成安装，并在“系统设置 → 通用 → 登录项与扩展”中批准系统扩展。
4. 插上网线并检查网络设置，通常不需要重启。

它是 **DriverKit 系统扩展，不是 KEXT**：

- 不要复制到 `EFI/OC/Kexts`。
- 不要在 `config.plist` 中添加该驱动。
- 适用于 macOS 15.2 或更高版本、Intel x86_64 和 PCI `1f0a:6801`。

## 声卡说明

CX8070 使用 AppleALC，启动参数中设置了：

```text
-alcdbg alcid=15
```

同时启用 `SSDT-HPET-CXDSP.aml` 及相关 ACPI Patch，用于 HPET/IRQ 修复。`SSDT-HDEF.aml` 和 `SSDT-HDEF-ALC21.aml` 是保留的测试方案，不要与当前方案同时启用。

如需尝试其他布局，优先修改启动参数中的 `alcid=`，避免通过多个入口重复注入 `layout-id`。

## 安全与维护说明

- 当前配置使用 `SecureBootModel=Disabled`、部分 SIP 关闭及 AMFI 相关参数，以满足第三方驱动加载需要，会降低系统安全限制。
- OpenCore 文件日志已关闭：`Misc → Debug → Target = 0`。需要排查启动问题时再临时开启。
- 修改 `config.plist` 后，应使用与当前 OpenCore 版本匹配的工具校验配置。
- 不要随意同时替换 OpenCore、全部 Kext 和系统版本；一次只改一项，便于定位问题。
- 睡眠唤醒、系统更新和第三方 NVIDIA 驱动兼容性不作保证。

## 致谢

- [OpenCore](https://github.com/acidanthera/OpenCorePkg) 及 Acidanthera 各驱动项目
- [zhou-hack/mechrevo-kuangshix-macos-efi](https://github.com/zhou-hack/mechrevo-kuangshix-macos-efi)：原始 EFI 和机型适配参考
- [OpenIntelWireless](https://github.com/OpenIntelWireless/itlwm)：AirportItlwm 基础项目
- laobamac：Tahoe AirportItlwm 构建
- [MiniYv（小禹）](https://github.com/MiniYv/yt6801-for-macOS)：YT6801 macOS DriverKit 驱动及安装器
- Motor-comm Corporation：底层 Linux `fuxi-gmac` 驱动

## 免责声明

本项目仅用于技术研究和特定机型适配，不提供任何可用性担保。安装黑苹果、修改 EFI、关闭安全机制或安装第三方驱动均可能导致系统无法启动、数据丢失或安全风险。操作前请备份重要数据，并自行承担使用风险。
