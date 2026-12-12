# SukiSU Nova 编译教程（手工）

> 公共步骤——环境、拉源码、公共补丁、配置生成、编译、ABI 门禁、打包、刷机——
> 见 [BUILD.md](BUILD.md) 第 1~2、4~10 章。本文只讲 SukiSU 专用的官方集成、
> 配置和验收点。
>
> **状态：2026-12-12 构建/开机通过。**
> root、SUSFS、lz4kd、Re-Kernel、NETFILTER、BBR3、HMBIRD、DROID SPACES 通过；
> **BBG 被 SukiSU 的 LSM hook 替换绕过，本教程明确关闭 BBG。**

## 0. 已验证结果

| 项 | 值 |
| --- | --- |
| 驱动 | `SukiSU-Nova/SukiSU-Nova` `builtin-new` |
| 驱动 commit | `5a3ec414` |
| 内核显示版本 | `30007`，UAPI `6` |
| 管理器 | `com.sukisu.nova` v3.0.0（`35000-6`），UAPI `6` |
| Hook / SUSFS | built-in + SUSFS inline v2.4.0 |
| ABI | 1082/1082 PASS |
| 状态 | 开机、root、SUSFS、lz4kd、Re-Kernel、除 BBG 外功能通过；BBG 不启用 |

## 1. 官方集成

SukiSU 官方文档：<https://sukisu.org/guide/how-to-integrate>

官方内置入口是 `kernel/setup.sh`，`builtin-new` 是当前内置驱动分支：

```bash
KSRC=/work/oneplus13-sukisu
cd "$KSRC/kernel_platform/common"

curl -LSs \
  "https://git.zako.shirkneko.top:20004/shirkneko/SukiSU/raw/branch/main/kernel/setup.sh" \
  | bash -s builtin-new
```

脚本会克隆 `KernelSU/`、建立 `drivers/kernelsu` 软链，并修改
`drivers/Makefile` / `drivers/Kconfig`，不需要再手工执行 `ln -s`。

官方文档里的命令使用 SukiSU 的 Gitea 源；`SukiSU-Nova/SukiSU-Nova` 的
`builtin-new` 是同一套驱动代码的 GitHub 镜像。优先使用官方 `setup.sh`，
不要手工复制 `kernel/`。

为了复现本次结果，切到已验证 commit：

```bash
git -C KernelSU checkout -B builtin-new 5a3ec414
git -C KernelSU rev-parse --short=8 HEAD
```

## 2. 配置

公共补丁按 [BUILD.md 第 4 章](BUILD.md#4-打功能补丁) 打完后，在
`gki_defconfig` 末尾追加：

```text
CONFIG_KSU=y
CONFIG_KSU_SUSFS=y
CONFIG_KSU_SUSFS_INLINE_HOOK=y
CONFIG_KSU_LSM_SECURITY_HOOKS=y

CONFIG_KSU_SUSFS_SUS_PATH=y
CONFIG_KSU_SUSFS_SUS_MOUNT=y
CONFIG_KSU_SUSFS_SUS_KSTAT=y
CONFIG_KSU_SUSFS_SPOOF_UNAME=y
CONFIG_KSU_SUSFS_OPEN_REDIRECT=y
CONFIG_KSU_SUSFS_SUS_MAP=y
CONFIG_KSU_SUSFS_SPOOF_CMDLINE_OR_BOOTCONFIG=y
CONFIG_KSU_SUSFS_HIDE_KSU_SUSFS_SYMBOLS=y
CONFIG_KSU_SUSFS_ENABLE_LOG=y
CONFIG_KSU_SUSFS_PRIORITY_UID_FILTER=y

# CONFIG_KSU_HACK_ARM64_BRANCH_LINK is not set
# CONFIG_KSU_TAMPER_SYSCALL_TABLE is not set
```

### 为什么明确关闭 BBG

SukiSU 的 `hook/lsm_hooks_list.c` 会替换
`security_hook_heads.file_permission` 的第一个 hook，并且只回调原来的第一个
函数。BBG 排在后面的 hook 会被跳过，表现就是“BBG 编译进了内核，但写入保护
分区仍然成功”。

这不是编译错误，也不是配置没打开，而是两套 hook 的实现冲突。需要 BBG 时请改用
BakaSU 或 FinaSU。SukiSU 教程不声称六项全过。

生成并检查配置：

```bash
make O=out ARCH=arm64 gki_defconfig
make O=out ARCH=arm64 olddefconfig

grep -E '^CONFIG_KSU|^CONFIG_KSU_SUSFS' out/.config
grep -E 'CONFIG_BBG|CONFIG_KSU_HACK_ARM64_BRANCH_LINK|CONFIG_KSU_TAMPER_SYSCALL_TABLE' \
  out/.config || true
```

## 3. 管理器签名

本次使用官方 release：

```text
SukiSU_Nova_v3.0.0_35000-arm64-v8a-release.apk
```

内核要认这个 APK，编译时传入它的签名信息：

```bash
make O=out ARCH=arm64 -j6 Image \
  KSU_EXPECTED_SIZE=0x035c \
  KSU_EXPECTED_HASH=947ae944f3de4ed4c21a7e4f7953ecf351bfa2b36239da37a34111ad29993eef
```

日志里应看到：

```text
-- KernelSU Manager signature size: 0x035c
-- KernelSU Manager signature hash: 947ae944f3de4ed4c21a7e4f7953ecf351bfa2b36239da37a34111ad29993eef
```

### 版本号看起来不一致是正常的

内核显示 `30007`，管理器显示 `35000`，但真正决定兼容的是 UAPI：

```text
内核 UAPI 6
管理器 UAPI 6
```

管理器首页能正常显示“工作中 / Built-in”，就不需要去改版本号。不要去伪造
`KSU_VERSION` 让两个数字看起来一样。

## 4. 编译、门禁、打包、刷机

继续按 [BUILD.md](BUILD.md)：

```text
第 6 章  生成 .config
第 7 章  make O=out ARCH=arm64 Image
第 8 章  ABI 门禁（1082/1082 PASS）
第 9 章  boot.img / AK3
第 10 章 刷入 / 回滚
```

本次编译耗时约 7 分 06 秒 / 7 分 18 秒（两次），ABI 1082/1082 PASS。
门禁 FAIL 不要刷。

## 5. 真机验收

| 项 | 期望 |
| --- | --- |
| 管理器 | `com.sukisu.nova`，v3.0.0（35000-6） |
| 内核 | `v3.0.0-5a3ec414@builtin-new` |
| root | `uid=0(root)`，`u:r:ksu:s0` |
| SUSFS | v2.4.0，GKI，10 项 feature |
| ZRAM | `[lz4kd]`，8.5 GiB，重启自动生效 |
| Re-Kernel | `grep -c rekernel /proc/kallsyms` → `18` |
| NETFILTER | ipset / ip6 NAT / TTL / HL |
| BBR3 | 可切 `bbr3` |
| HMBIRD | `hmbird enabled finished` |
| DROID SPACES | `/dev/ntsync` + 10 个命名空间 |
| BBG | **不启用** |
| 重启 | root / SUSFS / lz4kd 保持 |

验收命令见 [BEGINNER.md](BEGINNER.md) 和 [BUILD.md 第 10 章](BUILD.md#10-刷入与回滚)。

## 6. 常见问题

| 现象 | 处理 |
| --- | --- |
| 管理器提示版本不匹配 | 先看 UAPI 是否都是 6；不要只看 `30007` / `35000` 两个显示数字 |
| 管理器识别不到内核 | 检查 `KSU_EXPECTED_SIZE/HASH` 是否与当前 APK 一致 |
| 编译报 `SUSFS Inline requires CONFIG_KSU_SUSFS=y` | 配置里同时打开 `KSU_SUSFS` 和 `SUSFS_INLINE_HOOK` |
| BBG 明明 `=y` 却不拦截 | 这是 SukiSU 的 LSM hook 替换导致的已知冲突；本教程不启用 BBG |
