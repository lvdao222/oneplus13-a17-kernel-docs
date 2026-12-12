# FinaSU 编译教程（手工）

> 公共步骤——环境、拉源码、公共补丁、配置生成、编译、ABI 门禁、打包、刷机——
> 见 [BUILD.md](BUILD.md) 第 1~2、4~10 章。本文只讲 FinaSU 专用的官方集成、
> Built-In 配置、签名和验收点。
>
> **状态：2026-12-12 真机全项通过。**
> 设备 `CPH2653` / `sun` / `SM8750`，Android 17，slot `_a`，
> 内核 `6.6.118-android15-8-o-4k`，verified boot `orange`。

## 0. 已验证结果

| 项 | 值 |
| --- | --- |
| 驱动 | `LyraVoid/FinaSU` `v2.0.2`（commit `e2be5f05`） |
| 管理器 APK | `FinaSU_v2.0.2_33394-release.apk` |
| 包名 | `me.yuki.fina` |
| Hook | `CONFIG_KSU_HOOK_TRACEPOINT=y` + `CONFIG_KSU_SUSFS=y` |
| SUSFS | v2.4.0 |
| ABI | 1082/1082 PASS |
| 真机 | 开机、root、六项功能、SUSFS、lz4kd、Re-Kernel、重启保持全部通过 |

## 1. 官方集成

FinaSU 官方 Built-In 文档：

<https://github.com/LyraVoid/FinaSU/blob/master/docs/builtin-integration.md>

官方脚本是 `kernel/setup.sh`，它会克隆/使用 FinaSU checkout，把 `kernel/`
软链到 `drivers/kernelsu`，并修改 `drivers/Makefile` / `drivers/Kconfig`。

```bash
git clone https://github.com/LyraVoid/FinaSU.git /work/FinaSU
git -C /work/FinaSU checkout v2.0.2

KSRC=/work/oneplus13-finasu
cd "$KSRC/kernel_platform/common"
/work/FinaSU/kernel/setup.sh --dir /work/FinaSU
```

检查：

```bash
git -C /work/FinaSU rev-parse --short=8 HEAD
# e2be5f05
ls -l drivers/kernelsu
```

不要只复制 `kernel/` 后删掉 `.git`。FinaSU 的
`KSU_VERSION_FULL` 依赖 checkout 的 git 信息；拷走会显示
`v0.0.0-00000000@unknown`。

## 2. 打 SUSFS 和公共补丁

FinaSU 仓库只提供 SUSFS 的驱动侧接口；内核侧实现仍要按 SUSFS 打补丁。
本教程使用 `patches/` 里的 v2.4.0 快照：

```bash
PATCHES=/path/to/oneplus13-tutorial/patches
cd "$KSRC/kernel_platform/common"

patch -p1 -F 3 --forward < "$PATCHES/50_add_susfs_in_gki-android15-6.6.patch"
cp -a "$PATCHES/susfs4ksu/fs/." fs/
cp -a "$PATCHES/susfs4ksu/include/linux/." include/linux/
```

其余公共补丁按 [BUILD.md 第 4 章](BUILD.md#4-打功能补丁) 的顺序打：

```text
SUSFS → fengchi/HMBIRD → unicode → BBRv3 → ntsync → ghost task
```

注意：FinaSU 文档明确要求**不要把 SUSFS 的驱动侧补丁整份重打**，它的驱动已经
实现了自己的 hook 模型。这里只复制 SUSFS 的内核侧文件和主补丁。

## 3. Built-In 配置

FinaSU 官方要求：

| 配置 | 原因 |
| --- | --- |
| `CONFIG_KSU=y` | 编进 `vmlinux`，不是 LKM |
| `CONFIG_KPROBES=y` | Kconfig 依赖 |
| `CONFIG_KALLSYMS_ALL=y` | 运行时查 `sys_call_table` 等数据符号 |
| `CONFIG_EXT4_FS=y` | Kconfig 依赖 |
| `CONFIG_HEADERS_INSTALL=y` | preinit runner 必需 |
| `CONFIG_THREAD_INFO_IN_TASK=y` | `CONFIG_KSU_SUSFS` 依赖 |

在公共配置之后追加 FinaSU 专用项：

```text
CONFIG_KSU=y
CONFIG_KSU_HOOK_TRACEPOINT=y
# CONFIG_KSU_HOOK_SUSFS_INLINE is not set
CONFIG_KSU_DYNAMIC_MANAGER=y

CONFIG_KSU_SUSFS=y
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

CONFIG_KPROBES=y
CONFIG_KALLSYMS_ALL=y
CONFIG_EXT4_FS=y
CONFIG_HEADERS_INSTALL=y
CONFIG_THREAD_INFO_IN_TASK=y
```

本次固定使用 **Tracepoint + SUSFS**，不启用 SUSFS Inline。FinaSU 的两个后端是
编译期选择，不能运行时切换。

生成并检查配置：

```bash
make O=out ARCH=arm64 gki_defconfig
make O=out ARCH=arm64 olddefconfig

grep -E '^CONFIG_KSU|^CONFIG_KSU_SUSFS' out/.config
grep -E 'CONFIG_KSU_HOOK_(TRACEPOINT|SUSFS_INLINE)|CONFIG_HEADERS_INSTALL' \
  out/.config
```

## 4. 管理器签名和编译

本次使用官方 release：

```text
FinaSU_v2.0.2_33394-release.apk
```

内核要识别它，编译时必须传入官方 APK 的签名信息：

```bash
make O=out ARCH=arm64 -j6 Image \
  KSU_REQUIRE_PREINIT=1 \
  KSU_EXPECTED_SIZE=0x02cc \
  KSU_EXPECTED_HASH=2d89b50aaf1db013c2b6738f973f48b62ea21a3a8d7216bfec3521065d448458
```

日志里应看到：

```text
-- KernelSU version full: v2.0.2-e2be5f05@HEAD
-- KernelSU Manager signature size: 0x02cc
-- KernelSU Manager signature hash: 2d89b50aaf1db013c2b6738f973f48b62ea21a3a8d7216bfec3521065d448458
```

`KSU_REQUIRE_PREINIT=1` 是 make 变量，不是 `.config` 项。它确保缺少
`$(objtree)/usr/include` 时直接失败，而不是静默关闭 preinit。

本次编译耗时约 9 分 02 秒。产物：

```text
out/arch/arm64/boot/Image
out/vmlinux.symvers
```

## 5. ABI 门禁、打包、刷机

按 [BUILD.md 第 8~10 章](BUILD.md#8-abi-门禁最重要的一步) 做：

```text
ABI 门禁 PASS → 重打包 boot.img / 打 AK3 → fastboot 刷入或管理器安装 → 验收
```

本次期望 ABI 输出：

```text
待检模块总数   : 1082
合计：干净 1082 / 1082 | CRC 不符 0 | 符号缺失 0
module_layout 分布：{'0x4e276f37': 1082}
门禁结果: PASS
```

### 刷入

先用固件包里的原厂 `boot.img` 确认回滚路径，再刷自编镜像：

```powershell
adb reboot bootloader
fastboot devices
fastboot getvar current-slot

# 本次设备是 slot _a；如果 current-slot 是 b，就把 boot_a 改成 boot_b
fastboot flash boot_a D:\path\to\boot-new.img
fastboot reboot
```

也可以把 AK3 zip 放进手机，通过管理器“模块 → 从本地安装”刷入。

回滚：

```powershell
adb reboot bootloader
fastboot flash boot_a D:\path\to\stock-boot.img
fastboot reboot
```

不要拿自编内核备份冒充原厂 boot。用固件包 `images/boot.img`，或按
[BUILD.md 第 10.1 节](BUILD.md#101-怎么确认手里那个-bootimg-是真原厂)
检查 banner 里的 `kleaf@build-host`。

## 6. 真机验收

### 管理器识别

打开 FinaSU，首页应显示：

```text
工作中
版本：33394-7
<Built-In>
管理器版本  v2.0.2 (33394-7)
内核完整版本 v2.0.2-e2be5f05@HEAD
钩子类型    Tracepoint Syscall Redirect
```

### 第一次 root

Built-In 内核默认不授权 `adb shell`。第一次先：

1. 管理器 → 超级用户 → 搜索 `Shell`；
2. 打开 `com.android.shell` 的“超级用户”开关；
3. 验证：

```bash
adb shell "su -c id"
# uid=0(root) ... context=u:r:ksu:s0
```

### 全项结果

| 项 | 命令 | 实测 |
| --- | --- | --- |
| 内核 | `su -c 'cat /proc/version'` | `6.6.118-android15-8-o-4k` |
| Re-Kernel | `su -c 'grep -c rekernel /proc/kallsyms'` | `18` |
| ZRAM | `su -c 'cat /sys/block/zram0/comp_algorithm'` | `[lz4kd]` |
| ZRAM 容量 | `su -c 'cat /sys/block/zram0/disksize'` | `9126805504` |
| SUSFS | `su -c '/data/adb/ksu/bin/susfs show version'` | `v2.4.0`，GKI |
| SUSFS 功能 | `susfs show enabled_features` | 10 项全在 |
| BBG LSM | `cat /sys/kernel/security/lsm` | 含 `baseband_guard` |
| BBG 拦截 | loop 写入保护分区 | `Operation not permitted` + dmesg deny |
| NETFILTER | ipset / ip6 NAT / TTL / HL | 全部成功 |
| BBR3 | `sysctl -w net.ipv4.tcp_congestion_control=bbr3` | 成功 |
| HMBIRD | `echo 1 > /proc/hmbird_sched/scx_enable` | `hmbird enabled finished` |
| DROID SPACES | `/dev/ntsync` + `/proc/self/ns/` | 10 个命名空间 |
| 重启保持 | 重启后再测 | root / lz4kd / SUSFS 全部保留 |

BBG 的正确测法见 [PITFALLS.md 5.2](PITFALLS.md#52-刷后功能验收主动触发不是只看配置)。

## 7. 产物一致性

本次三项哈希逐一对上，说明“刷进去的就是发出来的”：

| 对象 | SHA256 |
| --- | --- |
| `boot-20991314-5200.img` | `f0d2c28e7a92b5377c2421f2ae8481acb4b16e8f3db344031316e6d1dff197dd` |
| 设备 `boot_a` 分区回读 | `f0d2c28e...6d1dff197dd` |
| `finasu-FinaSU_v2.0.2_33394-release.apk` | `a5b5f327f9230326687083d55dce88bf6723393c409b0337379a41ecd283f75e` |
| 设备已安装 `base.apk` | `a5b5f327...d283f75e` |

## 8. 本次踩到的两个点

### 8.1 第一次 `su` 不存在

不是内核坏了，是 Shell 不在 allowlist。FinaSU 的 `sucompat` 对未授权 uid
直接返回“文件不存在”，所以 shell 报 `su: inaccessible or not found`。
在管理器里给 Shell 授权即可。

### 8.2 ZRAM 模块容量写成 520 GB

旧测试把容量写成了 `558345748480`。现在改为 OnePlus 13 原厂默认：

```text
9126805504 bytes = 8.5 GiB
```

如果手机上还装着旧模块，改
`/data/adb/modules/zram-algo-lz4kd/config.prop` 后重新执行 `service.sh`，
或重新安装你使用的 ZRAM 模块。

## 9. 常见问题

| 现象 | 处理 |
| --- | --- |
| 编报 `Built-in KernelSU requires CONFIG_KALLSYMS_ALL=y` | 打开 `CONFIG_KALLSYMS_ALL=y` |
| 编报 `Target UAPI headers missing ... preinit runner is required` | 打开 `CONFIG_HEADERS_INSTALL=y`，并保留 `KSU_REQUIRE_PREINIT=1` |
| 管理器识别不到内核 | `KSU_EXPECTED_SIZE/HASH` 与 APK 不匹配，或用了重签 APK |
| 内核显示 `v0.0.0-00000000@unknown` | `kernel/` 被单独拷走，丢失了 FinaSU checkout 的 `.git` |
