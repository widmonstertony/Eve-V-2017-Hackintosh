# Eve V 2017 · macOS Tahoe · OpenCore 1.0.8

[浏览 EFI](./EFI/) · [查看 config.plist](./EFI/OC/config.plist) · [下载整个仓库](https://github.com/widmonstertony/Eve-V-2017-Hackintosh/archive/refs/heads/main.zip) · [文件校验值](./SHA256SUMS)

适用于初代 Eve V 的 Core m3-7Y30、Intel HD Graphics 615、8 GB 内存、128 GB SSD 版本。开发机系统为 macOS Tahoe 26.7.4（25G429），内屏为 2880 × 1920。其他批次的面板、触控和无线模块需要另行核对。

**当前状态**　这版已通过同版 ocvalidate 和文件完整性检查。蓝牙初始化与键盘盖启动稳定性仍待冷启动验证。公开配置清除了机器标识，使用前必须自行填写。

## 本次修订

| 项目 | 改动与测试重点 |
| --- | --- |
| Intel 蓝牙 | 针对 USB `8087:0A2B`，使用 [lshbluesky 社区版 IntelBluetoothFirmware 与 IntelBTPatcher 2.5.4](https://github.com/lshbluesky/IntelBluetoothFirmware/releases/tag/v2.5.4)，并启用 [BlueToolFixup 2.7.2](https://github.com/acidanthera/BrcmPatchRAM)。保留内部 USB 端口和蓝牙 NVRAM 初始化数据。 |
| 原装键盘盖 | 针对 `IOHIDDevice::didTerminate` 崩溃，限制 VoodooI2CHID 的多点触控、精密触控板、触控笔、触屏四类驱动只匹配 I²C 接口。USB 键盘盖交给系统 HID 驱动，需检查基本指针、按键与多指手势。 |
| 内屏触控 | 开发机上的触屏走 I²C。OpenCore 的 PlistPath 指向 [Eve-I2C.plist](./EFI/OC/Kexts/VoodooI2CHID.kext/Contents/Eve-I2C.plist)。原 Info.plist 和可执行文件保留。更新 kext 或重新生成配置时，请核对该路径。 |
| 引导与诊断 | 保留 RELEASE 版 OpenCore、OpenRuntime 和 OpenCanopy。启用 keepsyms=1、ApplePanic，常规启动日志保持关闭。公开测试包将 LauncherOption 设为 Disabled，避免改动固件启动顺序。 |

集成核显、内屏、触控、Wi-Fi 和电池状态曾在原配置下识别。内置音频没有随包启用。不要据此假定休眠、热插拔、外接显示或所有蓝牙设备均可用。

## 使用前

1. 备份现有 EFI 和可用的启动项。下载并解压仓库，在包含 `SHA256SUMS` 的目录执行 `shasum -a 256 -c SHA256SUMS`。校验应在修改配置前完成。
2. 编辑 `EFI/OC/config.plist` 的 `PlatformInfo → Generic`，按 [SMBIOS 指南](https://dortania.github.io/OpenCore-Install-Guide/extras/smbios-support.html) 填写本机的 `SystemSerialNumber`、`MLB`、`SystemUUID` 和 6 字节 `ROM`。USBMap 匹配 `MacBookPro16,2`。不要把填写后的配置、日志、NVRAM 或崩溃报告提交到公开仓库。
3. 用 [OpenCore 1.0.8](https://github.com/acidanthera/OpenCorePkg/releases/tag/1.0.8) 附带的 ocvalidate 校验配置。将整个 `EFI` 文件夹复制到独立 FAT32 测试 U 盘根目录，确认存在 `EFI/BOOT/BOOTx64.efi` 和 `EFI/OC/OpenCore.efi`。从固件一次性启动菜单选择 U 盘。不要覆盖内置盘的 Windows 启动路径。
4. 完全关机后再开机，首次测试先不接键盘盖或扩展坞。等两分钟，检查系统蓝牙能否打开、发现并连接设备。然后关机，接上原装键盘盖再测试启动，检查触屏、键盘和触控板。最后单独测试扩展坞。
5. 如启动失败，移除测试盘并从原启动项恢复。不要通过清空 NVRAM、强行开启所有测试驱动或提高 CPU 功耗限制来排查。

## 检查蓝牙重试

打开蓝牙后，在终端运行以下命令。间隔 90 秒再运行一次，对比启动次数及退出状态。首次初始化后如果 `runs` 仍每隔约半分钟增长，或日志仍出现 BlueTool 超时，说明问题尚未解决。稳定的计数也需要配合实际配对测试。

```sh
kmutil showloaded 2>/dev/null | grep -Ei 'IntelBluetoothFirmware|IntelBTPatcher|BlueToolFixup'
for service in com.apple.bluetoothd com.apple.BlueTool; do
  echo "$service"
  launchctl print "system/$service" | grep -E 'runs =|last exit code|pid ='
done
/usr/bin/log show --last 2m --style compact --predicate 'process == "BlueTool" AND eventMessage CONTAINS[c] "timed out"'
```

## 组件与参考

[OpenCorePkg](https://github.com/acidanthera/OpenCorePkg) · [OcBinaryData](https://github.com/acidanthera/OcBinaryData) · [Lilu](https://github.com/acidanthera/Lilu) · [VirtualSMC](https://github.com/acidanthera/VirtualSMC) · [WhateverGreen](https://github.com/acidanthera/WhateverGreen) · [BrightnessKeys](https://github.com/acidanthera/BrightnessKeys) · [RestrictEvents](https://github.com/acidanthera/RestrictEvents) · [NVMeFix](https://github.com/acidanthera/NVMeFix) · [ECEnabler](https://github.com/1Revenger1/ECEnabler) · [VoodooI2C](https://github.com/VoodooI2C/VoodooI2C) · [VoodooI2CHID](https://github.com/VoodooI2C/VoodooI2CHID) · [IntelBluetoothFirmware](https://openintelwireless.github.io/IntelBluetoothFirmware/FAQ.html) · ForbiddenItlwm 0.8.0 · USBMap

触控匹配策略参考了[同类 Tahoe 设备上的驱动冲突](https://github.com/harshavardhanr05/Dell-Precision-5510-Opencore-Tahoe#touchscreen)。各组件遵循原项目许可。


## Software license

Original configuration, scripts and documentation by widmonstertony may be used, modified and distributed commercially under the [MIT License](LICENSE). Keep the copyright and permission notice in all copies or substantial portions of the software.

Third-party material, including bootloaders, kexts, firmware, drivers, binaries, patches and artwork, remains under its own terms. Keep all upstream notices.
