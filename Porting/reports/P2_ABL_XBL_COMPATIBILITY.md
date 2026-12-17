# P2 ABL/XBL 兼容性 — TB-J716F vs OpenABL SM8250

只读离线解析（NixOS 仓库外 `~/build/env/openabl/p2-work/`）。四层严格分离：格式兼容 / 签名槽位格式 / 密码学有效+链可信 / XBL 实际接受。未绕过 Secure Boot、未伪造签名、未写设备。

## 1. 已确认

### 格式层 CONFIRMED
独立解析（按 `Core/AblImage.c:119-176` 偏移）：原厂 abl/xbl/xbl_config 与 OpenABL `abl_signed-SM8250.elf` 四者 **MBN v6 全等**，`@20` = phnum×48，表@168，**逐段 SHA384 全 PASS**。
- abl 双边同构：ELF32 ARM、entry `0x9fa00000`、phnum=3；hash 段 off4096（原厂 vaddr 0x9fa22000/filesz6712；OpenABL 0x9fa80000/2200）；LOAD（原厂 off12288/filesz139264；OpenABL off8192/524288=512KiB）；`_FVH` 在 LOAD+40，FV 长 = LOAD filesz。xbl（ELF64 phnum15）、xbl_config（ELF64/machine40 ⚠ 原样）同 v6 模式。
- 已知偏差 2 处：① `@16` total_size 语义差 120B（原厂 = filesz−168；qtestsign = filesz−48 含 meta；`AblImage.c` 不读 @16，XBL 是否校验 UNKNOWN）；② OEM meta 内容（下）。
- `AblImageMismatch` 按其判据比较原厂 vs OpenABL 返回 NULL——但它不比 @16、meta、证书身份、签名有效性、FV 大小。

### 签名槽位 CONFIRMED（仅尺寸/位置）；签名有效性 BLOCKED
- 布局一致：sig 256B @文件4408（abl 两边同偏移）。
- 原厂：真 RSA 签名（非平凡字节）。OpenABL：**全 0xFF 假签名**（独立复核 distinct=1）。qtestsign `hashseg.py:326` 实现即 `b'\xff'*256`，上方 TODO 明言真实签名未实现；`qtestsign.py` docstring："actually no signature generated! … works only for devices that have firmware secure boot disabled"。

### 证书链 CONFIRMED 互不相同
- 原厂 3 张 DER（1055/1095/1071，链区定长 6144+0xFF 填充）：叶「Lenovo Attestation Cert(for sm8250 pad)」serial01 2024→2044 RSA2048 rsassaPss →「Lenovo Attestation CA」serial05 2021→2041 →「Lenovo Root CA」自签 2021→2041；partial_chain 验签通过。
- OpenABL 2 张 DER（826/792，链区 1632）：qtestsign Attestation/Root「NOT SECURE」自签链（2023→9999，PKCS#1 SHA256）。链内自洽、构造上不可信（公开测试密钥、链与生产根不可锚定；私钥不复现）。
- OEM meta（120B@seg+48）：原厂 abl u32[2]=0x1C、xbl_config=0x25（与 qtestsign FW_SW_ID 表 abl/xbl-config 精确吻合，LIKELY=SW_ID 但 xbl 处为 0 矛盾、未证），[4]=0x40，[7]=2/0x102，[8]=0x6008。OpenABL 全零（qtestsign 对 v6 只写零、SW_ID 仅 v7/OU< v6 路径写）。

### XBL 接受 UNKNOWN
树内无 XBL 验签源码；patch 钩子在 ABL 内交接之后；qtestsign README 的泛化描述（融合根拒绝异链、签名仅关安全启动时不验）非本机证据。Android 路径与自更新亦不构成入口证据（原厂无 tag 时 staged 更新直接拒绝，首装须 fastboot）。

## 2. 尚未确认
| 命题 | 评级 |
|---|---|
| MBN/ELF 格式兼容 | CONFIRMED（@16/meta 偏差除外） |
| 签名槽位格式 | CONFIRMED（尺寸/位置） |
| 签名密码学有效 | BLOCKED（全 0xFF 假签名） |
| 链可信（J716F 融合根） | UNKNOWN（fuse 状态未取证；链本身 CONFIRMED 异源） |
| XBL 实际接受 | UNKNOWN（需授权设备测试） |
| 512KiB FV 拉入 | UNKNOWN（LIKELY 泛化加载，无本机 XBL 证据） |
| 无 OEM 私钥合法路径（融合量产机） | BLOCKED（现有证据） |

## 3. 证据与位置
- NixOS：`p2-work/{stock,scripts/p2_verify3.py,verify3_out.txt,certs3/,certs_openssl.txt}`；Windows 镜像哈希一致。代码：`Core/AblImage.{c,h}`、`Core/FwUpdate.c:125-223`、qtestsign 固定版 `f3df53a`（`qtestsign.py`/`mbn/hashseg.py`/`mbn/cert.py`）。

## 4. 风险 / 阻塞项
头号阻塞已从“MBN 版本未知”（P1）收窄为**签名层**：格式全等只证明容器一致。假签名 + NOT SECURE 公开链 + meta 全零在融合机上被拒为默认预期。唯一残余条件（工程/测试模式、OEM 授权解锁）无任何本机证据，须单独授权设备取证，不在本阶段尝试。

## 5. 下一阶段工作
见 `P2_SUMMARY.md`（授权路线图：先取证 fuse/安全启动状态与 EDL 握手，再决定 test-boot 或终止）。
