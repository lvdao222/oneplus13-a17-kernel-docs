# BakaSU 编译教程（手工）

> 公共步骤——环境、拉源码、功能补丁、配置生成、编译、ABI 门禁、打包、刷机——
> 见 [BUILD.md](BUILD.md) 第 1~2、4~10 章。本文只讲 BakaSU 专用的官方集成、
> 版本配对和验收点。

## 0. 已验证结果

| 项 | 值 |
| --- | --- |
| 驱动 | `Baka-SU/BakaSU`，官方 `kernel/setup.sh` |
| 本次驱动 | `dca70aef` / `KSU_VERSION=35307` |
| 管理器 | `com.resukisu.resukisu`，同一次 CI 的 arm64 APK |
| Hook / SUSFS | BakaSU SUSFS inline + SUSFS v2.4.0 |
| 状态 | 35307 构建 + ABI 1082/1082 通过；35294 已真机全项通过 |

## 1. 选 CI 同源 commit 和 APK

BakaSU 的内核版本号和管理器 `versionCode` 都来自提交数：

```text
KSU_VERSION = 30700 + git rev-list --count HEAD
```

所以驱动 commit 和管理器 APK 必须来自**同一次成功的 `build-manager` CI**。
找 `main` 上最近一次成功 run：

```bash
gh api \
  "repos/Baka-SU/BakaSU/actions/workflows/build-manager.yml/runs?branch=main&status=success&event=push&per_page=5" \
  --jq '.workflow_runs[] | [.head_sha, .id, .created_at] | @tsv'
```

记下第一行的 `head_sha` 和 run id。驱动用 `head_sha`，APK 从这次 run 的
`Manager-release` 产物里下载。不要拿“最新 main 的驱动 + 三个月前的 APK”。

本次验证使用 `dca70aef` / `35307`。你重编时按自己拿到的 CI run 换数字。

## 2. 用官方 setup 挂进内核树

假设源码目录是：

```bash
KSRC=/work/oneplus13-bakasu
cd "$KSRC/kernel_platform/common"
```

执行 BakaSU 官方脚本，并固定到 CI 的 `head_sha`：

```bash
curl -LSs "https://raw.githubusercontent.com/Baka-SU/BakaSU/main/kernel/setup.sh" \
  | bash -s <head_sha>
```

脚本会：

1. 克隆 `Baka-SU/BakaSU` 到当前树的 `KernelSU/`；
2. checkout 指定 commit；
3. 把 `KernelSU/kernel` 软链到 `drivers/kernelsu`；
4. 在 `drivers/Makefile` 加 `obj-$(CONFIG_KSU) += kernelsu/`；
5. 在 `drivers/Kconfig` 的 `endmenu` 前加 `source "drivers/kernelsu/Kconfig"`。

检查版本号和软链：

```bash
git -C KernelSU rev-parse --short=8 HEAD
git -C KernelSU rev-list --count HEAD
ls -l drivers/kernelsu
```

`rev-list --count` 的结果加上 30700，必须等于你准备安装的 BakaSU APK 的
`versionCode`。

## 3. 配置

公共补丁按 [BUILD.md 第 4 章](BUILD.md#4-打功能补丁) 打完后，在 BakaSU 的
`gki_defconfig` 末尾追加：

```text
CONFIG_KSU=y
CONFIG_KSU_SUSFS=y
CONFIG_KSU_MULTI_MANAGER_SUPPORT=y
CONFIG_KSU_TOOLKIT_SUPPORT=y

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
```

`CONFIG_KSU_SUSFS=y` 在 BakaSU 的 Kconfig 里是 **SUSFS Inline Hook** 选项；
不要再额外选 `CONFIG_KSU_TRACEPOINT_HOOK` 或 `CONFIG_KSU_MANUAL_HOOK`。

`KSU_TOOLKIT_SUPPORT` 只在你确实使用 ksu_toolkit 时打开，普通刷机不需要。

生成并检查配置：

```bash
make O=out ARCH=arm64 gki_defconfig
make O=out ARCH=arm64 olddefconfig
grep -E '^CONFIG_KSU|^CONFIG_KSU_SUSFS' out/.config
```

## 4. 编译

工具链和并发参数按 [BUILD.md 第 6~7 章](BUILD.md#6-生成内核配置) 设置：

```bash
make O=out ARCH=arm64 -j6 Image
```

BakaSU 驱动会自己使用仓库里的官方管理器签名，因此使用同一次 CI 的官方 APK
时不需要额外传 `KSU_EXPECTED_SIZE/HASH`。**不要重签 BakaSU 管理器 APK**，
除非你同时把新签名编译进内核。

产物：

```text
out/arch/arm64/boot/Image
out/vmlinux.symvers
```

## 5. ABI 门禁、打包、刷机

按 [BUILD.md 第 8~10 章](BUILD.md#8-abi-门禁最重要的一步) 做：

```text
ABI 门禁 PASS → 重打包 boot.img / 打 AK3 → fastboot 刷入或管理器安装 → 验收
```

期望 ABI 结果：

```text
待检模块总数   : 1082
合计：干净 1082 / 1082 | CRC 不符 0 | 符号缺失 0
module_layout 分布：{'0x4e276f37': 1082}
门禁结果: PASS
```

门禁 FAIL 不要刷。先检查配置基线、KABI 槽位和三个分区模块是否都解出来了。

## 6. 真机验收

| 项 | 期望 |
| --- | --- |
| 管理器 | `com.resukisu.resukisu`，首页显示工作中 / Built-in |
| 版本 | 管理器版本与内核驱动版本一致 |
| root | `su -c id` → `uid=0`，`u:r:ksu:s0` |
| SUSFS | `susfs show version` → `v2.4.0` |
| 六项功能 | BBG / NETFILTER / BBR3 / UNICODE / HMBIRD / DROID SPACES |
| ZRAM | `[lz4kd]` |
| Re-Kernel | `grep -c rekernel /proc/kallsyms` → `18` |

验收命令见 [BEGINNER.md](BEGINNER.md) 和 [BUILD.md 第 10 章](BUILD.md#10-刷入与回滚)。

## 7. 常见问题

| 现象 | 处理 |
| --- | --- |
| 管理器提示版本不匹配 | 驱动和 APK 不是同一次 CI；重新按 `head_sha` 配对 |
| 管理器显示“未安装” | APK 被重签过，或不是官方 CI 产物；换回同一次 CI 的 APK |
| 编译报 `You should use BakaSU as a git submodule` | `drivers/kernelsu` 不是软链，或 `KernelSU/.git` 被删 |
| SUSFS inline 检查失败 | 公共 SUSFS 补丁没打全；按 BUILD.md 4.1 重做 |
