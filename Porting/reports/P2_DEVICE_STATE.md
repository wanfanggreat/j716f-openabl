# P2 设备实际状态审计 — TB-J716F（只读）

结论：**BLOCKED — 三接口均无实机连接**。本轮未执行任何写操作、未解锁、未绕过权限；下列均为枚举级证据。

## 1. 已确认
| 接口 | 实测结果 |
|---|---|
| Windows PATH 的 adb/fastboot | `where.exe` 均无；PATH 无 Android 路径 |
| Windows SDK 副本 | `%LOCALAPPDATA%\Android\Sdk\platform-tools\`（adb/fastboot 37.0.3），`adb devices -l` 空、`fastboot devices` 空 |
| `D:\work\tools`、`windows-toolkit\tools` | 递归无 adb.exe/fastboot.exe（仅 README 占位） |
| NixOS | `/run/current-system/sw/bin/{adb,fastboot}` 37.0.0p1；仅一台网络 WayDroid 端点（非实机，未取信息），fastboot 空 |
| USB/PnP present-only | 无 Android/ADB/Fastboot/Qualcomm（VID_05C6）设备 |
| 串口 | COM3/COM4 均 BTHENUM 蓝牙 SPP，非 9008 |
| 历史 PnP | VID_18D1/22D9 Unknown（非在位）旧记录，仅驱动曾绑定，不代表当前连接 |

即平板当前不在 ADB、fastboot、9008 任一模式。活动槽、实机 GPT、misc 尾 4 KiB 占用、与 ZUI15 包版本一致性均无法取证（需连接后补测，见 §3）。

## 2. 尚未确认
- 当前启动模式 / Android 版本 / 活动 Slot / ABL·boot·dtbo·vbmeta 信息 / 实机 GPT / misc 大小与尾部占用——全部未读（无设备）。
- misc 尾部内容：无 root 不可读，本轮不尝试绕过；`partition-size:misc` 预期 1 MiB 待连接后 getvar 确认。

## 3. 证据与位置
- Windows present-only PnP、`Win32_SerialPort`、SDK `adb/fastboot devices` 实跑输出存仓库外临时目录；NixOS adb/fastboot 版本与 devices 输出（端点已隐去）。历史 PnP 序列号已隐去，不入报告。

## 4. 风险 / 阻塞项
- 硬阻塞 = 设备未连接。连接后严格按只读清单补测（禁止 flash/erase/set_active/unlock/format）：
```text
adb.exe shell getprop ro.build.fingerprint / ro.build.version.incremental
adb.exe shell getprop ro.boot.slot_suffix / ro.bootmode / ro.boot.verifiedbootstate
fastboot.exe getvar current-slot / slot-count / unlocked / product / version-bootloader
fastboot.exe getvar partition-size:abl_a / abl_b / misc / boot_a / vbmeta_a / dtbo_a
```
（Windows 用 SDK 全路径）；misc 内容无 root 保持 BLOCKED，待单独授权。

## 5. 下一阶段工作
设备连接后先枚举定位模式 → 按上清单只.read 补齐本报告缺口 → 任何进入 9008/握手动作另行请求用户确认（见 EDL 报告）。
