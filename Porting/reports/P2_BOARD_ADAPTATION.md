# P2 TB-J716F 板级适配分析

范围：只读。原厂证据来自 NixOS 既有 dtc 1.8.1 反编译文本 `~/tb_j716f_zui15/devicetree/{boot,dtbo}/dts/*.dts`。**Mainline Linux 源码本地不存在**（两机均只有 openabl/u-boot；仅在 los24 planning 文档见远端引用 wanfanggreat/j716f-mainline-linux@c51dc715 二手线索，未读源码）→ mainline 栏一律 UNKNOWN，不得据此移植参数。

## 1. 已确认

### 显示
- OpenABL：旋转优先 DTB panel 节点 `rotation`（`Core/DeviceTree.c:148-184`）→ XBL panel XML 0/180（`Core/Panel.c:107-136`）→ 竖屏猜 **270°**（`Core/Panel.c:138-160`，两例外 90°）→ 手动 0/90/180/270。Splash：`splash_region`/`cont_splash_region` 仅 `<0 addr 0 size>` 才回写 framebuffer（`Efi/Splash.c:60-190`）。PanelLines 表仅 Pocket Max/Air Y Pro/RP5 等，无 Lenovo（`Core/Panel.c:252-312`）。
- J716F 原厂（已证）：dtbo 含 `dsi_rm69380_edo_amoled_cmd`，panel-name「rm69380 amoled wqxga cmd mode dsi edo panel」，**双 DSI**（dsi-ctrl-num/phy-num 0/1），cmd mode，EDO；背光为 DCS（bl_ctrl_dcs），非 PMIC WLED；**全部 dtbo grep rotation 零命中**。base DTB 有 `cont_splash_region@9c000000`（具体 reg，非占位）。
- 差异/是否需改：旋转必然落回 270° 猜测（推测大概率错，须实机目视/手动档确认，不得预填他机值）；splash 节点名带 `@9c000000` 后缀，`DtNodeAtPath` 命中与否未证（且具体 reg 走原样保留）；PanelLines 对 Lenovo 为 NULL（no-op），不得移植 Pocket Max 的 WLED/GPIO（原厂 en 为 TLMM60）。SM8250 carveout 已排除 splash@9c000000（`Core/Carveouts.c:88-107`），与原厂一致。
- 实验：test-boot 录菜单方向逐档验证；串口日志 grep `splash:` 确认命中分支。

### 输入
- OpenABL：`Efi/Input.c:28-70` 高通扫描码（SCan_VOLUME_UP/DOWN、ESC=Back、SCAN_SUSPEND=电源键Select）；`Core/BootDecision.c:14-59` 按住键语义。
- J716F 原厂（已证）：PM8150 PON（kpdpwr=116 KEY_POWER、resin=114 KEY_VOLUMEDOWN，dtbo_0）+ gpio-keys overlay（VolUp 经 PM8150 GPIO；Lenovo 变体 dtbo_1 仅 vol_up）。物理映射齐全，但 XBL 向 OpenABL 上报的最终扫描码未证。
- 差异/实验：定性吻合、译码未证；不预设改代码。冷启按压矩阵（无键/VolUp/VolDown/PWR）对照 BootDecision 日志。

### USB / 电源
- OpenABL：SM8250 用 XBL 自带 host 栈（非 bundled），DWC3 回退 `0xA600000`，VBUS 经 SCHG 且硬编码 `USB_HOST_SCHG_PMIC_INDEX_8250=1`（`Core/UsbHostRegs.h:98-100`）；仅 revision 0x10011 有 GetChargerPmicIndex 查询路径。
- J716F 原厂（已证）：usb0 `ssusb@a600000` + `dwc3@a600000` snps,dwc3，基址吻合。但 VBUS/充电链在 **PM8150B sid2**（smb5_vbus regulator、pdphy vbus-supply、typec/otg 中断组、boost GPIO），另有 usb1@a800000。PM8150L 存在（wled slave5 等）。
- 差异/风险：OpenABL 的 SCHG@PMIC1 与板级 SMB5@sid2+boost 并非同一已证路径 → USB host 最大单点风险（推测）。**不得**未经日志就改 PMIC index。实验：USB ESP 冷启采 SCHG revision/EnableOtg/OTG 状态/PORTSC 全链。

### 存储 / DTB 模型
- OpenABL：`Core/Soc.c:17` SM8250(356) compatible 仅 `{"qcom,sm8250"}`；`Efi/Models.c:106-114` 不匹配则不可见，但 firmware-default 路径完整。
- J716F 原厂（已证）：base dtb 根 compatible **`qcom,kona`**（model「kona v2.1 SoC」）；dtbo overlays 根为 kona-cdp/mtp 等，**均不含 qcom,sm8250**。UFS `ufshc@1d84000`。
- 差异/是否需改：原厂 DTB 在模型菜单不可见，只能 firmware-default（首选）；不建议给 356 补 `qcom,kona`（过宽）。Linux 自带 DTB 用 `qcom,sm8250-*` 即可命中现有表。BLS overlays 上游未应用，若条目依赖 overlay 需另议。
- 实验：firmware-default 启动查 `/proc/device-tree` model/compatible；自备 sm8250 DTB 入 `\dtbs\qcom` 验命中。

## 2. 尚未确认
Mainline 实现四项 UNKNOWN；面板选中项、旋转正确值、按键译码、VBUS 驱动方均无实机证据。

## 3. 证据与位置
- OpenABL 代码见各行号；原厂 DTB：NixOS `~/tb_j716f_zui15/devicetree/{boot,dtbo}/dts/*.dts`（既有 dtc 反编译）。

## 4. 风险 / 阻塞项
- 三头号未证点：旋转（270°猜测）、VBUS（SCHG PMIC1 vs SMB5@sid2）、按键译码。禁止移植他机参数。

## 5. 下一阶段工作
按上实验项在 test-boot 后逐项定性，再议代码改动范围；Mainline 源码本地获取后补 mainline 列。
