# P3 Secure Boot 与 OEM 签名路线决策 — TB-J716F

性质：只读研究 + 静态分析 + 历史只读日志引用。本阶段未解锁、未刷写、未进 EDL、未改 fuse/安全启动状态、未伪造签名。结论：**无公开合法 OEM 签名路线 → OpenABL 假签名 ABL 路线 BLOCKED，不继续开发假签名 ABL。**

## 1. 已确认

### 设备状态（历史只读记录 + 本轮枚举）
- 本轮枚举：Windows SDK `platform-tools`（adb/fastboot 37.0.3）`devices` 均空；PnP 无 Android/Qualcomm/9008 设备；NixOS adb 仅见 WayDroid 网络端点（非实机）。**当前实时 props/getvar = BLOCKED（设备未连接）**。
- 历史 fastboot getvar（`D:\TB-J716F_los24\logs\getvar-all-2026-10-14b.txt`，非本轮实时）：`unlocked:yes`、`secure:yes`、`product:kona`、`current-slot:a`、`slot-count:2`、`kernel:uefi`、`is-userspace:no`、`variant:SM8 UFS`、`partition-size:abl_a/abl_b=0x100000`、`misc=0x100000`、`devinfo=0x1000`（raw）、`frp=0x80000`。
- 历史 ZUI 15.0.485 getprop（`logs/p3-e22-20261105/zui15-stock-20261105/getprop.txt`）：`ro.boot.fused=true`、`ro.boot.efuse=1`、`ro.boot.secboot=1`、`ro.boot.secureboot=1`、`ro.boot.flash.locked=0`、`ro.boot.verifiedbootstate=orange`、`ro.boot.vbmeta.device_state=unlocked`、`ro.boot.slot_suffix=_a`、`ro.boot.hardware=qcom`，指纹含 `15.0.485_240205`（serial 隐去）。
- 含义（CONFIRMED 区分）：该机此前已处于 **Android bootloader 解锁/AVB orange** 状态（devinfo 解锁标志），同时 **fuse/安全启动已启用**（fused/efuse/secboot/secureboot 均为真）。解锁状态只改变 ABL 层解锁/AVB/用户空间 fastbootd 行为，**不证明 XBL 接受未签名 ABL，也不覆盖 ABL 替换所需的 OEM 签名**。

### 原厂 ABL/XBL 静态证据
- 原厂 `abl.elf`（MBN v6，151,552 B）分析目录 `~/tb_j716f_zui15/native/archive/image/abl.elf/` 无效（Ghidra 仅识别 1 函数/0 字符串）；Agent 2 解包内层 FV（LZMA 段 GUID `98584eee…`，解压 430,280 B，仅内存分析）取得真实字符串：
  - 原厂 fastboot 命令表含 `oem device-info`、`oem off-mode-charge`、`oem enable/disable-charger-screen`、`oem select-display-panel`、`oem display-cmdline`、`continue`、`reboot-recovery`、`reboot-fastboot`、`reboot-bootloader`、`snapshot-update`、`getvar:`、`download:`。
  - **无** `flashing unlock/lock/get_unlock_ability`、`oem unlock`、`unlock_critical`、`testmode`/`engineering` 字样。对比：OpenABL 构建产物（解压 957,704 B）含这些命令；edk2 源 `QcomModulePkg/Library/FastbootLib/FastbootCmds.c` 将解锁命令置于 `ENABLE_UPDATE_PARTITIONS_CMDS`/`ENABLE_DEVICE_CRITICAL_LOCK_UNLOCK_CMDS` 宏下（`IsAllowUnlock`/`ReadAllowUnlockValue` 读 frp 末字节）。→ 原厂 ZUI 15.0.485 ABL 极可能编译时关闭解锁命令（LIKELY；本地文档也记载 bootloader 模式部分命令 unknown）。
  - 仍保留解锁/AVB 相关串（`IsAllowUnlock is %d`、`The boot loader is unlocked…`、`androidboot.verifiedbootstate=`、`LoadImageAndAuthVB2`、`ValidateVbmetaPublicKey` 附近 **`Use lenovo public key`**——属 Android vbmeta 公钥校验定制，非 ABL 自身签名）。
- 原厂 `xbl.elf`（3,506,680 B；分析树 `~/tb_j716f_zui15/native/archive/image/xbl.elf/` 4785 函数/32549 符号标签，无真实符号）含安全启动/认证/fuse 字符串与 SCM 调用证据：`Secure Boot: `、`boot_elf_loader.c`、`boot_authenticator.c`、`Auth Metadata`、`Segments hash check`、`SecFuseLib.c`、`QHEE`/`QSEE`、Qualcomm 证书主题 `XBL Sec Attestation Root CA 2`；反编译 `FUN_14821a70`→`FUN_14826438`（SCM `0x82000210`/`0x82000211` 等认证调用）。**无真实符号/源码，不能断言它具体校验哪些镜像及策略**。
- XBL 内嵌 `[ConfigParameters]` 文本：`SecurityFlag = 0xC4`（注释 `# SecBootEnableFlag = 0x1 …`，0xC4 未置 bit0）、`EnableShell = 0x1`、`DefaultBDSBootApp = "LinuxLoader"`、`AllowNonPersistentVarsInRetail = 0x1`。该文本是否活动生效/语义未知（UNKNOWN），不能据此判定“无安全启动”；设备属性仍报 secureboot=1。XBL 中无 unlock/engineering/testmode 字符串。

### OEM 签名/渠道
- P2 已证：原厂链 Lenovo Root CA→Lenovo Attestation CA→Lenovo Attestation Cert(for sm8250 pad)（rsassaPss，链长 6144，OEM meta 非零）；OpenABL qtestsign `-v6` 为全 0xFF 假签名 + 自签 `qtestsign … NOT SECURE` 测试链（PKCS#1，meta 全零）。
- 本地仓库与 `D:\TB-J716F_los24` docs/evidence/planning 未发现 Lenovo OEM 签名服务、授权固件通道、私钥或签名 oracle；工作区无私钥。工具包明确“不提供 Bootloader 解锁工具”；该机最初解锁渠道本地无记录（UNKNOWN）。

## 2. 尚未确认（UNKNOWN / BLOCKED）
| 命题 | 评级 |
|---|---|
| 当前实机连接/实时 props | BLOCKED（无设备；历史日志仅参考） |
| XBL 实际校验对象/策略（是否强制 Lenovo 链、是否接受 test-signed/hash-only；SecurityFlag=0xC4 作用） | UNKNOWN（无符号/源码；本轮禁设备测试） |
| 工程/测试模式存在性 | LIKELY 不存在（无任何本机/静态证据；fused/secure 属性反证） |
| 初始解锁渠道 | UNKNOWN |
| Lenovo 内部授权/工程签名渠道 | UNKNOWN（未发现公开合法渠道） |
| 解锁是否覆盖 ABL 替换 | 否（CONFIRMED 层级区分：devinfo/AVB 状态 ≠ XBL 信任根） |

## 3. 证据与位置
- 历史日志：`D:\TB-J716F_los24\logs\getvar-all-2026-10-14b.txt`、`logs/p3-e22-20261105/zui15-stock-20261105/getprop.txt`（主代理复核关键行一致）；本轮枚举输出存仓库外临时目录。
- 静态：NixOS `~/tb_j716f_zui15/native/archive/image/{abl,xbl}.elf/`、解包证据见 Agent 报告（未落盘二进制）；OpenABL 解压与源 `QcomModulePkg/Library/BootLib/LinuxLoaderLib.c`、`FastbootCmds.c`。
- 文档：`windows-toolkit/docs/03-LOS24.md`、`docs/operations/history/FLASH-GUIDE.md`、`docs/archive/los21/...`（解锁相关）。

## 4. 风险 / 阻塞项
1. **签名层硬阻塞**：无 OEM 私钥/公开合法签名渠道、无工程模式证据；OpenABL 假签名+公开测试链不可作为可刷产物。**禁止继续开发/刷写假签名 ABL**。
2. 不将历史 `unlocked:yes`/orange 误读为 XBL 放宽；不伪造 Lenovo 签名；不写 QFPROM/fuse/改安全启动。
3. 实时设备读数为 BLOCKED，连接后仅只读 getprop/getvar（不重启、不解锁）。

## 5. 决策与下一步
- **路线 C（OEM 授权签名 + OpenABL）判 BLOCKED**：停止 OpenABL 假签名 ABL 方向，不伪造签名、不支持绕过。
- 保留原厂 ABL 的前提下研究路线 A（外置 EFI 应用）与路线 B（Android Boot Image 启动 Linux），详见 P3_SUMMARY。
- 设备连接后仅做只读 PROP/GETVAR 补证（清单见上）；任何 EDL/写入另需明确授权。
