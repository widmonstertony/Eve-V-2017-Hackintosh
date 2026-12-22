# Eve V 2017 · OpenCore 1.0.8

适用于初代 Eve V，Intel Core m3-7Y30、HD Graphics 615、8 GB 内存、128 GB SSD，内屏为 2880 × 1920。其他处理器、面板或网卡版本需要单独核对。

**[下载 EFI 测试包](./Eve-V-2017-OC-1.0.8.zip)** · [查看配置](./config.plist)

原机在 macOS Tahoe 26.7.4（25G429）下识别 Metal 3，内屏 60 Hz，逻辑分辨率 1440 × 960。可观察到 IntelAccelerator、X86PlatformPlugin 和电池状态。此处记录的是原机运行状态。新版通过静态检查，尚未实机重启验证。

## 改动

- OpenCore、OpenRuntime、OpenCanopy 和 U 盘入口均采用 [OpenCore 1.0.8 RELEASE](https://github.com/acidanthera/OpenCorePkg/releases/tag/1.0.8)。关闭启动调试日志，移除调试启动参数，选择器等待时间由 10 秒调至 5 秒。此项影响引导阶段，暂无桌面性能提升的实测结果。
- 保留原机 SSDT-EVE、USBMap、内屏 EDID、核显参数和 `revpatch=sbvmm`。保留原配置中的 `SecureBootModel=Disabled`，SIP 配置为零。
- 已移除未启用的 SimpleHDA、PS/2 和蓝牙驱动。内置音频和蓝牙不在本包支持范围内。Wi-Fi、触控、休眠唤醒与外接显示仍需逐项测试。
- 已清除机器标识。压缩包不含 Windows 引导文件、启动日志或 NVRAM 备份。

## 首次试启动

1. 保留现有 EFI 备份和可用启动盘。解压后，在解压目录执行 `shasum -a 256 -c SHA256SUMS`。请在改配置前完成校验。
2. 编辑 `EFI/OC/config.plist` 的 `PlatformInfo → Generic`，按 [SMBIOS 指南](https://dortania.github.io/OpenCore-Install-Guide/extras/smbios-support.html) 填写自己的 `SystemSerialNumber`、`MLB`、`SystemUUID` 和 6 字节 `ROM`。保留 `MacBookPro16,2`，USBMap 与其匹配。请勿上传填好标识的文件。
3. 用同版 `ocvalidate` 检查改好的配置。将整个 `EFI` 目录放到空白 FAT32 测试 U 盘的根目录，确认有 `EFI/BOOT/BOOTx64.efi`。从固件的一次性启动菜单选择该 U 盘。
4. 核对内屏、亮度、触控、Wi-Fi、电池、USB 和睡眠唤醒。若失败，移除 U 盘，选择原有启动项。双系统请保留内置盘的 `EFI/Microsoft` 和原来的 `EFI/Boot`，不要用本包覆盖整个内置 EFI。

## 组件

[OpenCorePkg](https://github.com/acidanthera/OpenCorePkg) · [OcBinaryData](https://github.com/acidanthera/OcBinaryData) · [Lilu](https://github.com/acidanthera/Lilu) · [WhateverGreen](https://github.com/acidanthera/WhateverGreen) · [VirtualSMC](https://github.com/acidanthera/VirtualSMC) · [RestrictEvents](https://github.com/acidanthera/RestrictEvents) · [NVMeFix](https://github.com/acidanthera/NVMeFix) · [BrightnessKeys](https://github.com/acidanthera/BrightnessKeys) · [ECEnabler](https://github.com/1Revenger1/ECEnabler) · [VoodooI2C](https://github.com/VoodooI2C/VoodooI2C) · [VoodooI2CHID](https://github.com/VoodooI2C/VoodooI2CHID) · ForbiddenItlwm 0.8.0 · USBMap

各组件遵循各自的许可条款。
