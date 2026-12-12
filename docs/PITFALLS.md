# 踩坑与解决 —— OnePlus 13 Android 17 自定义内核

这份文档记录**所有踩过的坑**，包括为什么踩、怎么发现、怎么解决、以后怎么避免。
比 [BUILD.md](BUILD.md) 详细得多。BUILD 讲"怎么做"，这份讲"为什么这么做"和"做错会怎样"。

> 这是跨多个阶段积累的历史记录。涉及具体编译和刷机命令时，以
> [BUILD.md](BUILD.md) 和三个管理器分教程的现行手工流程为准。

分四类：

1. **致命坑** —— 直接导致开不了机
2. **静默坑** —— 不报错，但结果是错的
3. **环境坑** —— 机器 / 工具链问题
4. **判断坑** —— 把正常现象当成故障

---

## 第一部分：致命坑

### 1.1 第一次尝试为什么必然失败

这是整个项目最重要的一课。第一次编出来的包**不可能开机**，
而且不是刷法问题，是内核 ABI 和设备完全不匹配。

#### 现象

刷入后卡在第一屏（OnePlus logo），20 分钟无进展，无 adb，无自动进 recovery。
`fastboot flash boot` 刷原厂 boot 立刻恢复正常。

#### 事后对比

| 检查项 | 失败的 v1 | 设备实际 | 后果 |
| --- | --- | --- | --- |
| `module_layout` CRC | `0xedf6731b` | `0x4e276f37` | 1080 个模块全部拒绝加载 |
| 符号 CRC 匹配率 | 12,779 / 24,558（52%） | — | 11,779 个不匹配 |
| `CONFIG_CFI_CLANG` | `n` | `y` | ABI 断裂 |
| `CONFIG_SHADOW_CALL_STACK` | `n` | `y` | ABI 断裂 |
| `CONFIG_KASAN` | `GENERIC` | `HW_TAGS` | ABI 断裂 |
| `CONFIG_DYNAMIC_SCS` | 缺失 | `y` | ABI 断裂 |
| `CONFIG_UNWIND_TABLES` | 缺失 | `y` | ABI 断裂 |
| `Image` 大小 | 51.6 MB | 36.8 MB | 带 ASAN 插桩，多出 15 MB |

#### 根因 1：用 Bazel 编了纯 GKI 目标

第一次用的命令是：

```bash
./tools/bazel build //common:kernel_aarch64
```

`//common:kernel_aarch64` 产出的是 **ACK 纯 GKI config**，不是 OnePlus 的 vendor config。
它不知道 OnePlus 用了 CFI、SCS、HW_TAGS KASAN 这些加固特性。

当时以为 `//msm-kernel:sun_perf_dist` 才是对的，但它"analysis 卡死"了，于是退回纯 GKI。
后来看日志才发现：`sun_perf_dist` 其实在正常编译 UAPI headers（1063 秒），
只是机械盘慢，不是死锁。**在正确的目标上放弃了，退到了一个错误的目标上。**

而实际上，看 `msm_kernel_la.bzl` 就明白没必要死磕 perf variant：

```python
base_kernel = "//common:kernel_aarch64"
build_boot  = False
```

perf variant 的 `build_boot=False`，**boot 里的 Image 本来就来自 common**。
真正的问题不是目标选哪个，而是 **config 从哪来**。

#### 根因 2：用宿主编译器跑 savedefconfig

改完 defconfig 后，为了满足 Bazel 的 `savedefconfig does not match` 检查，
在宿主机上跑了：

```bash
make -C common O=/tmp/xxx ARCH=arm64 savedefconfig
```

宿主机装的是 Ubuntu 自带的 clang（版本不同，也没有 Android 的补丁）。
`savedefconfig` 内部会跑大量 `cc-option` 探测，判断编译器支持哪些特性：

```
checking for clang option -fsanitize=kernel-address... no
checking for clang option -fsanitize=hwaddress... no
checking for clang option -fsplit-linker... no
```

**全部失败**。于是 Kconfig 认为这些特性"编译器不支持"，把它们从 defconfig 里静默删掉：

- `CONFIG_CFI_CLANG` → `n`
- `CONFIG_SHADOW_CALL_STACK` → `n`
- `CONFIG_KASAN_HW_TAGS` → `n`
- `CONFIG_DYNAMIC_SCS` → `n`
- `CONFIG_UNWIND_TABLES` → `n`

**整个过程零报错、零警告。** 编译顺利通过，产物看起来完全正常。

#### 教训

1. **内核配置必须用目标工具链解析**。就是 `prebuilts/clang/host/linux-x86/clang-r510928`，
   和原厂 `/proc/version` 里那个
   `Android (11368308, +pgo, +bolt, +lto, +mlgo, based on r510928) clang version 18.0.0`
   一字不差。
2. **"编译成功"没有任何意义**。必须有 ABI 门禁，否则你不知道自己编了个什么。
3. **配置基线不要猜、不要抄别人的内核**。直接从原厂 `boot.img` 里提取，
   那是唯一权威来源。

---

### 1.2 版本串必须钉死（但原因和你想的不一样）

#### 先纠正一个流传很广的错误说法

网上（包括本文档早期版本）常说：

> 版本串多一个字符 → vermagic 不匹配 → 模块全部加载失败 → 卡第一屏

**这个因果链是错的。** 本机实测反证：

```text
内核        : 6.6.118-android15-8-o-4k
正在运行的 vendor 模块: 136 个 vermagic 为
            6.6.118-android15-8-o-g1524d9b076be-4k
```

版本串完全不同，模块照样加载成功。

#### 真正的原因

`CONFIG_MODVERSIONS=y` 时，`same_magic()` **跳过第一段**：

```c
int same_magic(const char *amagic, const char *bmagic, bool has_crcs)
{
	if (has_crcs) {
		amagic += strcspn(amagic, " ");   /* 跳过内核版本串 */
		bmagic += strcspn(bmagic, " ");
	}
	return strcmp(amagic, bmagic) == 0;   /* 只比后面的 flags */
}
```

所以模块能不能加载，看的是**后半段 flags 一致 + `module_layout` 的 CRC 一致**，
跟版本串首段无关。

#### 那为什么还要钉死版本串

| 影响 | 说明 |
| --- | --- |
| `/lib/modules/<release>/` | `modprobe` 按这个路径找模块 |
| vendor_boot 第一阶段 | Android 按版本串决定加载哪套模块 |
| OPLUS 驱动 | `oplus_bsp_*` 里有字符串比较 |
| 可辨认性 | `uname -r` 一眼看出跑的是不是自己编的 |

结论：**版本串要钉成原厂值 `6.6.118-android15-8-o-4k`，这是对的；
但"不钉就卡第一屏"的说法是错的。真正决定开机的是 `module_layout` CRC。**

#### 为什么 `CONFIG_LOCALVERSION` 解决不了

试过三种"正规"做法，全部失败：

| 尝试 | 结果 |
| --- | --- |
| `CONFIG_LOCALVERSION="-4k"` + `CONFIG_LOCALVERSION_AUTO=y` | `6.6.118-android15-8-o-4k-ge1b346b6b4f4-dirty` |
| `CONFIG_LOCALVERSION="-android15-8-o-4k"` + 关掉 AUTO | `6.6.118-4k`（前缀被 `KERNELVERSION` 吃掉） |
| 加 `localversion` 文件 | 同上，`setlocalversion` 会拼上 `-g<sha>` |

原因在 `scripts/setlocalversion` 的最后一行：

```sh
echo "${KERNELVERSION}${file_localversion}${config_localversion}${LOCALVERSION}${scm_version}"
```

- `KERNELVERSION` = `6.6.118`
- `file_localversion` = `localversion*` 文件内容（我们写 `-android15-8-o`）
- `config_localversion` = `CONFIG_LOCALVERSION`（`-4k`）
- `LOCALVERSION` = 环境变量（空）
- `scm_version` = git describe 结果（`-ge1b346b6b4f4-dirty` 或 `+`）

只要 `CONFIG_LOCALVERSION_AUTO=y`，`scm_version` 就一定带 git 信息。
关掉 AUTO 则 `scm_version` 变成 `+`（因为工作区不干净）。
把 `LOCALVERSION` 设成空串能让 `+` 消失，但 `config_localversion` 还是会被拼进去，顺序也不对。

#### 最终解法

直接改 `scripts/setlocalversion` 最后一行：

```sh
echo "6.6.118-android15-8-o-4k"
```

简单粗暴，但 100% 可控。**这是唯一可靠的做法**——
原厂内核也是这么干的，所以它的 `uname -r` 才是干净的 `-o-4k`。

#### 怎么验证版本串对了

编完先别刷，直接查：

```bash
strings out/arch/arm64/boot/Image | grep -m3 '6.6.118'
```

应该只看到：

```
6.6.118-android15-8-o-4k
```

如果看到 `-ge1b346` 或结尾 `+`，说明没改对。

---

### 1.3 `CONFIG_SYSVIPC` 会让 task_struct 错位

#### 现象

开了 `CONFIG_SYSVIPC=y` 之后，门禁报 `module_layout` CRC 变了，
或者能开机但一堆厂商驱动加载失败。

#### 原因

`struct task_struct` 是内核里最核心的结构体，**它的布局是 ABI 的一部分**。
厂商模块（1080 个 `.ko`）在编译时，把字段偏移写死进了机器码。

原厂内核里这段是：

```c
#ifdef CONFIG_SYSVIPC
	struct sysv_sem			sysvsem;
	struct sysv_shm			sysvshm;
#endif
```

而原厂 `CONFIG_SYSVIPC` 是 **`n`**。所以这两个成员**根本不存在**，
后面的字段（`last_switch_count`、各种指针等）紧挨着排。

我们一开 `CONFIG_SYSVIPC=y`，这两个成员就被插进去了，
**后面所有字段的偏移全部后移**。结果 1080 个模块按旧偏移读字段 →
读到垃圾数据 → 各种诡异崩溃，或者干脆起不来。

#### Android 的解法：KABI 预留槽位

Google 早就想到了这个问题。`include/linux/android_kabi.h` 提供了：

```c
#define ANDROID_KABI_RESERVE(n)      unsigned long android_kabi_reserved##n
#define ANDROID_KABI_USE(n, member)  union { unsigned long android_kabi_reserved##n; member; }
```

`struct task_struct` 里有 8 个这样的槽位，每个 8 字节，位置固定。
厂商要用新字段时占用一个槽位，**结构体总大小和后面字段的偏移都不变**。

#### 正确的改法

```c
	// 原位置注释掉
	// struct sysv_sem			sysvsem;
	// struct sysv_shm			sysvshm;

	// 槽位 6/7/8 承载
#ifdef CONFIG_SYSVIPC
	ANDROID_KABI_USE(6, struct sysv_sem sysvsem);
	_ANDROID_KABI_REPLACE(ANDROID_KABI_RESERVE(7); ANDROID_KABI_RESERVE(8), struct sysv_shm sysvshm);
#else
	ANDROID_KABI_RESERVE(6);
	ANDROID_KABI_RESERVE(7);
	ANDROID_KABI_RESERVE(8);
#endif
```

`_ANDROID_KABI_REPLACE` 是"占两个槽位"的宏，因为 `struct sysv_shm` 超过 8 字节。

#### 槽位不能乱选

**`ANDROID_KABI_RESERVE(1)` 已经被 `dmabuf_info` 占用**：

```c
	ANDROID_KABI_USE(1, struct task_dma_buf_info *dmabuf_info);
```

用 1 会和它冲突，编译直接报重复定义。实际测试 6/7/8 是空的
（2~5 也被别的东西占了）。

**怎么确认哪些槽位空着**：直接看 `struct task_struct` 里现有的 `ANDROID_KABI_USE` 调用。

#### 验证方法

改完编出来，门禁应该 PASS，且 `module_layout` 是 `0x4e276f37`。
如果 CRC 变了，说明结构体还是被改了，回去检查是不是还有别的地方插了成员。

---

### 1.4 `CONFIG_TRIM_UNUSED_KSYMS` 会让模块缺符号

#### 现象

门禁报一堆 `符号缺失`（unresolved），但配置看起来没问题。

#### 原因

`CONFIG_TRIM_UNUSED_KSYMS=y` 会让内核**只导出实际被用到的符号**。
问题是它判断"用到"是基于**内核自己的模块**，不包括厂商那 1080 个外部模块。
结果厂商模块需要的符号被裁掉了，加载时 `Unknown symbol xxx`。

#### 解法

```text
# CONFIG_TRIM_UNUSED_KSYMS is not set
```

关掉之后，内核导出符号从 16,405 增加到 16,447（多 42 个），
设备上能加载的模块从 693 增加到 700。

#### 副作用

内核体积略增（约 200 KB），可以忽略。

---

### 1.5 BBG 的 `BBG_BLOCK_BOOT` 会让你刷不了内核

#### 现象

刷了带 BBG 的内核之后，想再刷新内核，管理器提示"分区被保护，写入失败"。

#### 原因

BBG（Baseband Guard）是 LSM 模块，默认会保护 `boot` / `recovery` 分区。
`CONFIG_BBG_BLOCK_BOOT=y` 时，连 root 都无法写 `boot` 分区。

#### 解法

```text
CONFIG_BBG_BLOCK_BOOT=n
CONFIG_BBG_BLOCK_RECOVERY=n
```

保留对 `modem` / `persist` / `efs` 这些真正关键分区的保护，
放开 `boot` / `recovery`，这样管理器才能刷内核。

#### 验证 BBG 真的在工作

```bash
adb shell su -c 'dd if=/dev/zero of=/dev/block/by-name/modem bs=4096 count=1'
# 期望：dd: /dev/block/by-name/modem: Permission denied

adb shell su -c 'dmesg | grep baseband_guard | tail -3'
# 期望：baseband_guard: deny write to protected partition dev=...
```

---

## 第二部分：静默坑

### 2.1 `CONFIG_TCP_CONG_BBR3` 会被静默丢弃

#### 现象

配置里写了 `CONFIG_TCP_CONG_BBR3=y`，编译也过了，但 `out/.config` 里找不到它，
或者设备上 `tcp_available_congestion_control` 里没有 `bbr3`。

#### 原因

BBRv3 的 Kconfig 定义在 `if TCP_CONG_ADVANCED` 块里面：

```kconfig
if TCP_CONG_ADVANCED
config TCP_CONG_BBR3
	tristate "BBRv3 TCP"
	...
endif
```

`CONFIG_TCP_CONG_ADVANCED=n` 时整个块被跳过，`TCP_CONG_BBR3` 这个符号
**根本不存在**。Kconfig 遇到未知符号不会报错，直接忽略。

#### 解法

```text
CONFIG_TCP_CONG_ADVANCED=y
CONFIG_TCP_CONG_BBR3=y
```

顺序无所谓（`olddefconfig` 会处理依赖），但两个都必须有。

#### 验证

```bash
grep TCP_CONG_ADVANCED out/.config   # 必须是 =y
grep TCP_CONG_BBR3 out/.config       # 必须是 =y

adb shell 'cat /proc/sys/net/ipv4/tcp_available_congestion_control'
# 期望：reno bbr bbr3 cubic
```

#### 为什么默认拥塞控制还是 cubic

`CONFIG_DEFAULT_TCP_CONG="bbr3"` 在 `out/.config` 里会被改回 `cubic`。
这不是 bug —— Android 的 `init.rc` 会在开机时写 sysctl 覆盖它。
想用 BBR3 就在系统里手动设：

```bash
adb shell su -c 'sysctl -w net.ipv4.tcp_congestion_control=bbr3'
```

---

### 2.2 `xt_HL.c` 同时注册 TTL 和 HL，没有独立的 `xt_TTL.c`

#### 现象

想在 `ip6tables` 里用 `-j HL`，但开了 `CONFIG_NETFILTER_XT_TARGET_TTL` 却找不到。

#### 原因

IPv4 的 `TTL` 和 IPv6 的 `HL` 是同一个源文件 `net/netfilter/xt_HL.c` 注册的：

```c
static struct xt_target hl_tg_reg[] __read_mostly = {
	{ .name = "TTL", .family = NFPROTO_IPV4, ... },
	{ .name = "HL",  .family = NFPROTO_IPV6, ... },
};
```

对应的 Kconfig 是 `NETFILTER_XT_TARGET_HL`（不是 `_TTL`）。

#### 正确的配置

```text
CONFIG_NETFILTER_XT_TARGET_HL=y     # 提供 TTL(v4) 和 HL(v6) 两个 target
CONFIG_NETFILTER_XT_MATCH_HL=y      # 提供 TTL(v4) 和 HL(v6) 两个 match
CONFIG_IP_NF_TARGET_TTL=y           # 让 v4 mangle 表能用 TTL
CONFIG_IP_NF_MATCH_TTL=y
CONFIG_IP6_NF_TARGET_HL=y           # 让 v6 mangle 表能用 HL
CONFIG_IP6_NF_MATCH_HL=y
```

#### 验证

```bash
adb shell su -c 'cat /proc/net/ip_tables_targets'  | grep -E 'TTL|HL'
adb shell su -c 'cat /proc/net/ip6_tables_targets' | grep -E 'TTL|HL'

adb shell su -c 'iptables  -t mangle -A POSTROUTING -j TTL --ttl-set 64'
adb shell su -c 'ip6tables -t mangle -A POSTROUTING -j HL  --hl-set  64'
```

两条都应该成功。

---

### 2.3 IPv6 MASQUERADE 依赖 IPv6 NAT

#### 现象

`CONFIG_IP6_NF_TARGET_MASQUERADE=y` 开了，但
`ip6tables -t nat -j MASQUERADE` 报错。

#### 原因

`IP6_NF_TARGET_MASQUERADE` 依赖 `IP6_NF_NAT`。后者在很多机型上是 `n`
（Android 默认不做 IPv6 NAT，因为运营商一般直接给 v6 地址）。

#### 解法

```text
CONFIG_IP6_NF_NAT=y
CONFIG_IP6_NF_TARGET_MASQUERADE=y
```

#### 验证

```bash
adb shell su -c 'ip6tables -t nat -A POSTROUTING -s fd00::/8 -j MASQUERADE'
# 无输出 = 成功
```

---

### 2.4 ipset 要开全部子项，不能只开 `CONFIG_IP_SET`

#### 现象

`CONFIG_IP_SET=y` 开了，但 `ipset create foo hash:net` 报
`Kernel error received: Operation not supported`。

#### 原因

`CONFIG_IP_SET` 只是框架。每种集合类型（`hash:ip`、`hash:net`、`bitmap:port` 等）
都是独立的 Kconfig 项。

#### 完整列表

```text
CONFIG_IP_SET=y
CONFIG_IP_SET_MAX=65534
CONFIG_IP_SET_BITMAP_IP=y
CONFIG_IP_SET_BITMAP_IPMAC=y
CONFIG_IP_SET_BITMAP_PORT=y
CONFIG_IP_SET_HASH_IP=y
CONFIG_IP_SET_HASH_IPMAC=y
CONFIG_IP_SET_HASH_IPMARK=y
CONFIG_IP_SET_HASH_IPPORT=y
CONFIG_IP_SET_HASH_IPPORTIP=y
CONFIG_IP_SET_HASH_IPPORTNET=y
CONFIG_IP_SET_HASH_MAC=y
CONFIG_IP_SET_HASH_NET=y
CONFIG_IP_SET_HASH_NETIFACE=y
CONFIG_IP_SET_HASH_NETNET=y
CONFIG_IP_SET_HASH_NETPORT=y
CONFIG_IP_SET_HASH_NETPORTNET=y
CONFIG_IP_SET_LIST_SET=y
CONFIG_NETFILTER_XT_SET=y      # 让 iptables 能用 -m set
```

#### 验证

```bash
# 1) 内核侧：确认 -m set 匹配器已注册
adb shell su -c 'iptables -A INPUT -m set --match-set nosuchset src -j DROP'
#    期望输出：Set nosuchset doesn't exist   ← 这正说明 ipset 子系统在工作

# 2) 内核配置项数量（本内核是 18 项）
adb shell su -c 'zcat /proc/config.gz | grep -c "^CONFIG_IP_SET"'
```

> **坑**：Android 系统镜像里**没有 `ipset` 用户态命令**。
> 如果你直接敲 `ipset create t hash:net`，会得到
> `/system/bin/sh: ipset: inaccessible or not found`，
> 这**不是**内核没编进去，而是手机里没有这个程序。
> 要用的话，自己把 `ipset` 二进制推到 `/data/local/tmp/` 再执行。

---

### 2.5 `savedefconfig does not match` 是 Bazel 的硬检查

#### 现象

用 Bazel 编译时报：

```
ERROR: savedefconfig does not match common/arch/arm64/configs/gki_defconfig
```

#### 原因

Kleaf 要求 `gki_defconfig` 必须是"已经 `savedefconfig` 过"的最小形式。
手工往里面追加 `CONFIG_xxx=y` 之后，它就不再是最小形式了。

#### 解法（如果用 Bazel）

```bash
make -C common O=/tmp/sd ARCH=arm64 gki_defconfig
make -C common O=/tmp/sd ARCH=arm64 savedefconfig
cp /tmp/sd/defconfig common/arch/arm64/configs/gki_defconfig
```

**但这里有个陷阱**：必须用 prebuilts 的 clang，否则 `cc-option` 会失败，
静默删掉 CFI/SCS 等配置（见 1.1 根因 2）。

#### 本项目的做法

**不用 Bazel**，直接用 `make O=out Image`。这样没有 `savedefconfig` 检查，
也没有 Bazel 的 analysis 开销。

---

## 第三部分：环境坑

### 3.1 机械盘 + 高并发 = 随机编译失败

#### 现象

```
unable to rename temporary 'kernel/sched/.foo.o.tmp': No such file or directory
```

或：

```
make[3]: *** No rule to make target 'drivers/gpu/....o'. Stop.
```

#### 原因

`make` 的规则是"先写 `.tmp`，再 `rename` 成正式名"。
机械盘寻道延迟高，多个 rename 并发时会互相踩，
导致临时文件还没写完就被改名。

#### 实测数据

| 并发 | 失败文件数 |
| --- | --- |
| `-j12` | 8 个（每次不同） |
| `-j6` | 5 个（每次不同） |
| `-j1` | 0 |

#### 解法

`-j6` + 重试循环。因为每次失败的文件不同，重试时会增量前进：

```bash
for attempt in $(seq 1 10); do
  make -j6 Image && break
  grep -q 'unable to rename temporary' build.log || exit 1
done
```

**关键**：只对 rename 错误重试。如果是真实的编译错误（语法、缺符号），
重试一万次也没用，必须立刻停。

#### 根本解法

换 SSD。这是唯一能让 `-j12` 稳定工作的办法。

---

### 3.2 WSL2 的 dpkg 中断

#### 现象

```
E: dpkg was interrupted, you must manually run 'dpkg --configure -a' to correct the problem.
```

#### 原因

上次 `apt install` 被中断（WSL 关闭、Ctrl+C、磁盘满）。

#### 解法

```bash
sudo dpkg --configure -a
sudo apt install -f
```

然后重新装你要的东西。

---

### 3.3 解 `vendor_boot.img` 需要 lz4 legacy 格式

#### 现象

```bash
lz4 -d vendor_ramdisk.bin out.cpio
# 报错：Unrecognized header
```

#### 原因

Android 的 `vendor_boot` ramdisk 用的是 **lz4 legacy** 格式
（magic `0x184C2102`），不是标准 lz4 frame（magic `0x184D2204`）。

#### 解法

Ubuntu 的 `lz4` 命令能自动识别：

```bash
lz4 -d -c vendor_ramdisk.bin > out.cpio
```

还不行就用 `-l` 强制 legacy：

```bash
lz4 -d -l -c vendor_ramdisk.bin > out.cpio
```

---

### 3.4 `system_dlkm.img` 是 erofs，不是 ext4

#### 现象

```bash
debugfs -R "rdump /lib/modules ." system_dlkm.img
# 报错：Bad magic number in super-block
```

#### 原因

`system_dlkm` 从 Android 13 开始改用 **erofs**（只读压缩文件系统），
`vendor_dlkm` 还是 ext4。

#### 解法

```bash
sudo apt install -y erofs-utils
fsck.erofs --extract=/tmp/out system_dlkm.img
```

`fsck.erofs` 名字里带 `fsck`，但 `--extract` 是解包功能，不检查完整性。

---

### 3.5 `git ls-remote` 超时但仓库本身是好的

#### 现象

```bash
git ls-remote https://github.com/xxx/yyy refs/heads/zzz
# 卡 60 秒后返回空
```

但浏览器打开仓库页面正常。

#### 原因

- 网络到 GitHub 的 git 协议被限速
- 或者仓库地址本身错了（404 时 git 会重试，表现为超时）

#### 排查顺序

```bash
# 1. 先看仓库页面是否存在
curl -o /dev/null -w '%{http_code}\n' https://github.com/owner/repo

# 2. 再看分支列表
git ls-remote --heads https://github.com/owner/repo

# 3. 如果 2 能通但 1 不通，说明分支名写错了
```

**本项目实际踩到的**：`Numbersf/BakaSU` 分支 `BakaSU` 已 404，
真实地址是 `Baka-SU/BakaSU` 分支 `main`。网上很多老教程还是旧地址。

---

### 3.6 复制 BakaSU 时把 `.git` 也带走了

#### 现象

编译日志里出现：

```
-- BakaSU version code: 30700
```

而不是预期的 `35294`。管理器装好后提示内核版本不匹配。

#### 原因

`cp -a /tmp/bakasu/kernel/. "$KSU/"` 会把 `.git` 目录一起复制。
上游 `Kbuild` 里有：

```make
LOCAL_GIT_EXISTS := $(shell test -e $(KSU_SRC)/../.git && echo 1 || echo 0)
KSU_LOCAL_VERSION := $(shell cd $(KSU_SRC); git rev-list --count HEAD)
KSU_VERSION := $(shell expr 30000 + $(KSU_LOCAL_VERSION) + 700)
```

复制进来的 `.git` 是浅克隆，`rev-list --count HEAD` 返回 0，
于是 `KSU_VERSION = 30000 + 0 + 700 = 30700`。

#### 解法

```bash
rm -rf "$KSU/.git"
```

然后把 `Kbuild` 里的版本号写死（见 [BUILD.md](BUILD.md) 第 3 章）。

---

### 3.7 管理器 APK 和内核驱动不是同一次 CI（版本号对不上）

#### 现象

管理器首页能显示「内核版本」和「管理器版本」，但两者数字不一样，例如：

```
内核版本    v4.2.0-rc3-6a9851e0
管理器版本  v4.2.0-rc3 (35257/13)
```

或者首页弹出黄色警告卡：

```
require_manager_version   /   require_kernel_version
```

#### 原因

两边的版本号是**各算各的**，公式完全相同：

```kotlin
// BakaSU/manager/build.gradle.kts 第 46 行
extra["managerVersionCode"] = 30000 + getGitCommitCount() + 700
```

```make
# BakaSU/kernel/Kbuild
KSU_LOCAL_VERSION := $(shell cd $(KSU_SRC); git rev-list --count HEAD)
KSU_VERSION := $(shell expr 30000 + $(KSU_LOCAL_VERSION) + 700)
```

**都是 `30700 + 提交数`。** 但如果你：

- 内核用 `main` 的最新 commit（4594 → 35294）
- APK 用三个月前下载的 `BakaSU_v4.2.0-rc3_35257`（对应 4557）

两边就差 35 个版本号。

#### 注意：判定"能不能用"的不是这个数字

`HomePage.kt` 里的判定用的是 **`UAPIVersion`**，不是 `KSU_VERSION`：

```kotlin
if ((systemStatus.kernelUAPIVersion ?: 1) > systemStatus.managerUAPIVersion) {
    WarningCard(message = "require_manager_version")   // 管理器太旧
} else {
    WarningCard(message = "require_kernel_version")    // 内核太旧
}
```

`KSU_VERSION` 只影响显示。所以"数字不一样"本身不会让你丢 root，
但会让功能开关（新 UAPI 才有的能力）被判定为不可用。

#### 解法：两边都跟"最近成功的 CI"走

不要分别取「分支 HEAD」和「Releases 里的 APK」。正确做法：

```bash
# 1. 找 main 上最近一次成功的 build-manager CI
gh api "repos/Baka-SU/BakaSU/actions/workflows/build-manager.yml/runs?branch=main&status=success&event=push&per_page=5" \
  --jq '.workflow_runs[] | [.id, .head_sha] | @tsv'

# 2. 用这次 run 的 head_sha 作为内核驱动 commit
# 3. 下载这次 run 的 Manager-release 产物作为 APK
```

同一次 run 的 `head_sha` 既决定驱动源码，也决定 APK 的 `versionCode`，
所以两边天然一致。

手工流程同样按这个规则做：编译失败就往前再找一个成功的 CI run，
**驱动和 APK 一起换**，不要只换其中一边。

#### 还有个更隐蔽的坑：签名哈希

内核里写死了一组管理器签名（`kernel/manager/manager_sign.h`）：

```c
#define EXPECTED_SIZE_BAKASU 0x377
#define EXPECTED_HASH_BAKASU "d3469712b6214462764a1d8d3e5cbe1d6819a0b629791b9f4101867821f1df64"
```

APK 的签名对不上，内核根本不认它是管理器 —— 表现是管理器能装、能开，
但一直显示"未安装"或拿不到 root。所以 **APK 必须来自官方 CI，不能自己重签**，
除非你同时把新签名编译进内核（`KSU_EXPECTED_SIZE` / `KSU_EXPECTED_HASH`）。

验证方法：用 APK 签名检查工具查看管理器的证书大小与 SHA-256，两个值都要和
`manager_sign.h` 里的一致。BakaSU 官方签名基准是：

```text
0x0377
d3469712b6214462764a1d8d3e5cbe1d6819a0b629791b9f4101867821f1df64
```

#### 重签名时还必须关掉 v1 签名

内核会主动拒绝带 v1 签名的 APK：

```c
if (has_v1_signing) {
    pr_err("Unexpected v1 signature scheme found!\n");
    goto invalid;
}
```

`apksigner` 默认会同时生成 v1+v2+v3。必须显式关掉：

```bash
apksigner sign --v1-signing-enabled false \
               --v2-signing-enabled true \
               --v3-signing-enabled true ...
```

否则管理器装了也识别不了，而且日志里只有一行 `Unexpected v1 signature scheme found`，
很容易被忽略。

---

### 3.8 `security/baseband-guard` 只软链了两个文件

#### 现象

编译到 `security/` 阶段直接停下：

```
make[5]: *** No rule to make target 'security/baseband-guard/baseband_guard.o',
          needed by 'security/baseband-guard/built-in.a'.  Stop.
```

但前面明明打印了 `-- BBG was enabled!`，看起来配置是对的。

#### 原因

BBG 的挂载方式是"把整个目录链进 `security/`"：

```bash
ln -s ../Baseband-guard security/baseband-guard
```

如果只链了两个文件（`Makefile`、`Kconfig`），kbuild 进到
`security/baseband-guard/` 目录后找不到 `baseband_guard.c`，
自然就没有 `baseband_guard.o` 这个目标。

```text
# 错的（只有两个软链，没有 .c）
security/baseband-guard/
├── Makefile -> ../../Baseband-guard/Makefile
└── Kconfig  -> ../../Baseband-guard/Kconfig

# 对的（整个目录是软链）
security/baseband-guard -> ../Baseband-guard
```

#### 解法

```bash
cd kernel_platform/common
rm -rf security/baseband-guard
ln -s ../Baseband-guard security/baseband-guard
ls security/baseband-guard/        # 应该能看到 baseband_guard.c
```

手工做法也是整目录软链。如果 `security/baseband-guard/` 不是软链，或里面只有
`Makefile` / `Kconfig`，先删掉再重新按上面命令链接。

> 这个坑的迷惑之处在于：BBG 自己的 Makefile 打印了一堆"检查通过"的日志，
> 真正报错的是上一层 kbuild，看起来像是内核配置问题。

---

### 3.9 `--depth=1` 克隆 BakaSU，版本号算成 30701

#### 现象

编译日志：

```
-- BakaSU version code: 30701
```

而不是 35294。管理器装上一看版本差了三万多。

#### 原因

```make
KSU_LOCAL_VERSION := $(shell cd $(KSU_SRC); git rev-list --count HEAD)
KSU_VERSION := $(shell expr 30000 + $(KSU_LOCAL_VERSION) + 700)
```

`--depth=1` 是浅克隆，历史只有 1 个提交，`rev-list --count HEAD` 返回 1，
于是 `KSU_VERSION = 30000 + 1 + 700 = 30701`。

#### 解法

用 **blobless** 克隆，而不是 shallow：

```bash
# 对：完整历史，但不下载文件内容，约 30 秒 / 几十 MB
git clone --filter=blob:none https://github.com/Baka-SU/BakaSU.git bakasu

# 错：只有 1 个提交
git clone --depth=1 https://github.com/Baka-SU/BakaSU.git bakasu
```

验证：

```bash
cd bakasu && git rev-list --count HEAD    # 应该 > 4000
```

> 判断依据不是"克隆快不快"，而是 `rev-list --count` 能不能数到全部历史。
> 顺便说：管理器 APK 的 `versionCode` 也是同一个公式算的，
> 所以浅克隆不仅让数字错，还必然和 APK 对不上。

---

## 第四部分：判断坑（正常现象，别当故障）

### 4.1 `WARNING at mm/page_alloc.c:3101`

#### 长什么样

```
[    3.05] WARNING: CPU: 0 PID: 1 at mm/page_alloc.c:3101 get_page_from_freelist+0x...
```

#### 是什么

厂商 `camera.ko` 在 probe 时用 `__GFP_NOFAIL` 申请 order>1 的大块内存。
内核的 `get_page_from_freelist` 有个 `WARN_ON_ONCE` 检查这个组合
（因为 `__GFP_NOFAIL` + 大块分配容易导致 OOM 死等）。

#### 要不要管

**不用管**。这是 `WARN_ON_ONCE`（只打一次），不是 Oops。

判断标准：

| 关键字 | 严重程度 |
| --- | --- |
| `WARNING:` | 诊断信息，系统继续跑 |
| `Unable to handle kernel` | 真 Oops，进程被杀 |
| `Internal error` | 真故障 |
| `Kernel panic` | 系统崩了 |
| `BUG:` | 内核逻辑错误 |

#### 验证

```bash
adb shell su -c 'dmesg | grep -cE "Unable to handle|Internal error|Kernel panic"'
# 期望：0
adb shell 'dumpsys media.camera | head -5'
# 相机服务正常
```

---

### 4.2 `Unbalanced IRQ 425 wake disable`

#### 长什么样

```
[   17.4] WARNING: CPU: 3 PID: 1234 at kernel/irq/manage.c:... Unbalanced IRQ 425 wake disable
```

#### 是什么

`qca_cld3`（高通 WiFi 驱动）的 wake 中断计数不配对。
这是高通驱动的已知现象，原厂内核也会打。

#### 要不要管

**不用管**。WiFi 功能正常（实测 ping 223.5.5.5，20-28ms，0% 丢包）。

---

### 4.3 `cpudmof` 8 个 kthread 常驻 D 状态

#### 长什么样

```
[  121.83] oplus_bsp_dfr_hung_task_enhance: INFO: task cpudmof/2:1080 blocked for more than 60 seconds.
           qcom_dmof_kthread_fn+0x150/0x2dc [qti_dmof_scmi]
```

`ps` 里能看到 `cpudmof/0` 到 `cpudmof/7` 八个线程，状态全是 `D`（不可中断睡眠）。

#### 是什么

高通 DMOF（Dynamic Margin Optimization Framework）的 SCMI 驱动，
**设计上就是阻塞等待固件事件**。常驻 `D` 状态是正常的。

#### 为什么触发 hung_task

原厂 config 就是 `CONFIG_DETECT_HUNG_TASK=y` + `DEFAULT_HUNG_TASK_TIMEOUT=120`。
120 秒没被唤醒就打印 INFO。这在高通平台上是常态。

#### 要不要关 `DETECT_HUNG_TASK`

**绝对不要**。关了会失去真正的死锁检测能力
（真的驱动卡死你也不会知道）。

正确做法：无视它。因为：

- 只触发 `INFO`，不是 `panic`（`BOOTPARAM_HUNG_TASK_PANIC` 没开）
- `qti_dmof_scmi` 是 vendor_dlkm 里的原厂模块，没被修改
- 系统功能全部正常

---

### 4.4 `/sys/kernel/sched_penalty/` 不是 HMBIRD 的

#### 踩坑经过

看到 `/sys/kernel/sched_penalty/parameters/{fps, penalty_headroom, target_pid}`
这三个参数，以为是 HMBIRD 调度的开关，写了半天文档。

#### 实际

这三个参数属于 **OPLUS 另一套 `sched_penalty` 机制**
（`kernel/sched/` 下的独立代码），和 HMBIRD 没关系。

**HMBIRD 的接口全部在 `/proc/hmbird_sched/` 下**，一共 32 个节点。

#### 验证方法

```bash
adb shell su -c 'ls /proc/hmbird_sched/'
# 应该看到 32 个文件，包括 scx_enable, hmbird_stats, slim_walt_ctrl 等

adb shell su -c 'cat /proc/hmbird_sched/scx_enable'
# 0（默认不接管调度）
```

---

### 4.5 HMBIRD 默认 `scx_enable=0` 不是 bug

#### 现象

编译进去了，`/proc/hmbird_sched/` 也在，但 `scx_enable=0`，
`hmbird_stats` 全是 0，看起来"没在工作"。

#### 原因

HMBIRD 是 OPLUS 的**按需启用**调度框架。SCX 类挂在核心里，
由 vendor 的 `oplus_bsp_sched_ext.ko` / `oplus_bsp_game_opt.ko`
在需要时（游戏、重载场景）写 `scx_enable=1` 接管。

平时保持 0 是**设计行为**，不是编译错误。

#### 怎么验证它真的能用

```bash
adb shell su -c 'echo 1 > /proc/hmbird_sched/scx_enable'
adb shell su -c 'dmesg | tail -5'
# 期望：<hmbird_sched>:hmbird enabled finished

adb shell su -c 'echo 0 > /proc/hmbird_sched/scx_enable'
# 期望：<hmbird_sched>:hmbird disabled finished
```

#### 怎么确认编译进去了

```bash
strings out/arch/arm64/boot/Image | grep -c hmbird
# 期望：100+（实测 140 处）

nm out/vmlinux | grep -c hmbird
# 期望：176 个符号
```

---

### 4.6 `toybox unshare` 不支持 `--mnt` / `--time`

#### 现象

```bash
adb shell su -c 'unshare --mnt --time /bin/sh'
# 报错：unshare: Unknown option '--mnt'
```

以为内核缺命名空间。

#### 实际

Android 用的是 **toybox** 版 `unshare`，功能比 util-linux 的少，
只支持 `-i -m -n -p -u -U`，不支持长选项。

#### 验证内核命名空间是完整的

```bash
adb shell su -c 'ls /proc/self/ns/'
# 应该看到：cgroup ipc mnt net pid pid_for_children time time_for_children user uts
```

10 个全在就说明内核支持。

---

### 4.7 `module_layout` CRC 比较必须去掉 `0x` 前缀

#### 现象

门禁报 4,709 个 CRC mismatch，但配置明明是对的。

#### 原因

两个来源的格式不同：

| 来源 | 格式 |
| --- | --- |
| `vmlinux.symvers` | `0x4e276f37<TAB>module_layout<TAB>vmlinux<TAB>EXPORT_SYMBOL` |
| 模块 `__versions` 段 | 裸 4 字节小端整数 `37 6f 27 4e` |

直接字符串比较 `0x4e276f37` vs `4e276f37` 当然不等。

#### 解法

```python
crc = p[0].strip().lower()
if crc.startswith('0x'):
    crc = crc[2:]
crc = crc.zfill(8)
```

---

### 4.8 门禁只查 `vendor_dlkm` 会漏 776 个符号

#### 现象

只拿 `vendor_dlkm` 的 464 个模块做门禁，报大量 `unresolved`：

```
ipc_log_string                x47
qcom_smem_get                 x31
panel_event_notifier_register x12
```

但这些符号明明在原厂内核里是有的。

#### 原因

开机加载 1080 个模块，分三处：

| 分区 | 数量 |
| --- | --- |
| `vendor_boot` 的 ramdisk | 520 |
| `vendor_dlkm` | 464 |
| `system_dlkm` | 96 |

`smem.ko`（导出 `qcom_smem_get`）、`qcom_ipc_logging.ko`（导出 `ipc_log_string`）
都在 **ramdisk** 里。只查 `vendor_dlkm` 当然找不到它们。

#### 解法

门禁必须：

1. 合并三个分区的**全部模块导出符号**成一张表
2. 用这张表判断"未解析符号"

---

### 4.9 AVB footer 的 `orig_size` 必须等于 `vbmeta_offset`

#### 现象

重打包的 boot.img 刷进去后，fastboot 报
`FAILED (remote: 'Error verifying the received boot image')`，
或者刷成功但开机失败。

#### 原因

Android boot.img 的结构：

```
[header 4096B][kernel][padding][vbmeta][padding][AVB footer 64B]
```

AVB footer 里有几个关键字段：

| 偏移 | 字段 | 含义 |
| --- | --- | --- |
| 12 | `original_image_size` | 原始镜像总大小（不含 footer） |
| 20 | `vbmeta_offset` | vbmeta 结构的位置 |
| 28 | `vbmeta_size` | vbmeta 的大小 |

换内核后 kernel 段变长，`vbmeta_offset` 必须跟着变。
而且 **`original_image_size` 必须等于 `vbmeta_offset`**，
否则 AVB 校验会认为镜像被截断。

#### 解法

```python
new_vb_off = PAGE + kpad                        # 新内核对齐后的偏移
struct.pack_into('>Q', foot, 12, new_vb_off)    # original_image_size
struct.pack_into('>Q', foot, 20, new_vb_off)    # vbmeta_offset
struct.pack_into('>Q', foot, 28, vb_sz)         # vbmeta_size
```

最后补齐到分区大小 `100,663,296` 字节。

#### 注意

vbmeta 的**内容**还是原厂的，签名对新内核无效。
但设备是 `verifiedbootstate=orange`（已解锁），bootloader 不校验 boot 分区，
所以能启动。这是解锁设备的正常路径。

**锁定 bootloader 的状态下，这个镜像一定会被拒绝。**

---

### 4.10 AK3 只能改 boot，不要碰其他分区

#### 设计决定

`anykernel.sh` 里：

```sh
BLOCK=boot
```

只换 boot 里的 kernel，**不改** `dtbo` / `vendor_boot` /
`vendor_dlkm` / `system_dlkm`。

#### 为什么

- `vendor_boot` 里的 ramdisk 包含第一阶段模块（520 个），和原厂 kernel 配套
- `dtbo` 是设备树覆盖，和硬件版本绑定
- `vendor_dlkm` / `system_dlkm` 的模块靠 vermagic + CRC 匹配内核

只换 kernel、其他全保持原厂，是**风险最小**的做法。

#### 什么时候需要改别的

只有当你**改了内核的 ABI**（比如改了 `struct task_struct` 但没用 KABI 槽位），
才需要重新编译所有 vendor 模块。本项目通过 KABI 槽位避免了这一点。

### 4.11 补丁文件用 CRLF 行尾会全部 reject

#### 现象

```text
patch: **** malformed patch at line 8: ...
```

或者每一个 hunk 都 `FAILED`，但文件内容肉眼看起来完全正常。

#### 原因

补丁里每一行都是**精确匹配**。文件如果是 Windows 的 CRLF 行尾，
`patch` 会拿 `"  foo\r"` 去匹配源码里的 `"  foo"`，当然对不上。
Git 在 Windows 上默认 `core.autocrlf=true`，会把文本文件自动转成 CRLF，
补丁尤其容易中招。

#### 解决

```bash
# 1) 转成 LF
sed -i 's/\r$//' *.patch
# 或
python3 -c "import sys,io; [io.open(f,'wb').write(io.open(f,'rb').read().replace(b'\r\n',b'\n')) for f in sys.argv[1:]]" *.patch

# 2) 让 Git 以后别再碰它们（仓库根目录的 .gitattributes）
cat >> .gitattributes <<'EOF'
*.patch -text
*.cfg   -text
EOF
```

#### 验证

```bash
git ls-files --eol | grep -E 'crlf|mixed'
# 补丁文件不应该出现在结果里
```

本项目发布前就踩过这个：7 个补丁里有 4 个是 CRLF，转成 LF 之后
在干净 `git archive HEAD` 上 dry-run 才全部 CLEAN。

### 4.12 往 `by-name/modem` 写成功，不代表 BBG 失效

#### 现象

```bash
adb shell su -c 'dd if=/dev/zero of=/dev/block/by-name/modem bs=1 count=1'
# 1+0 records in
# 1+0 records out
# 1 bytes copied            ← 写成功了？BBG 没生效？
```

#### 真相

OnePlus 13 的分区表里**没有 `modem` 这个名字**，只有 `modem_a` / `modem_b`。
`dd` 的 `of=` 指向不存在的路径时，内核会**新建一个普通文件**并写进去，
所以"成功"了，但跟分区保护毫无关系。

更糟的是，这个文件会留在 `/dev/block/by-name/` 里，污染目录：

```bash
adb shell su -c 'ls -l /dev/block/by-name/modem'   # -rw-r--r-- 1 root root 1 ...
adb shell su -c 'rm -f /dev/block/by-name/modem'   # 删掉
```

#### 正确的测法

见 5.2 节的"BBG 的正确测法"。核心两点：

1. 用**真实存在的分区名**（`modem_a`），或者用 loop 设备
2. 必须用 `su -c` 触发（BBG 只对 ksu / su / magisk 域生效）

#### 一句话

**`dd` 写成功，先确认那个路径真的是块设备。** `ls -l` 看到 `-rw-r--r--`
就说明你写的是个普通文件。

### 4.13 `ipset: inaccessible or not found` 不是内核缺功能

#### 现象

```bash
adb shell su -c 'ipset create t hash:net'
# /system/bin/sh: ipset: inaccessible or not found
```

#### 原因

Android 系统镜像**不包含 `ipset` 这个命令行程序**。
内核侧的 `CONFIG_IP_SET*` 18 项全开，`iptables -m set` 也能正常工作，
但用户态没有对应的可执行文件。

#### 怎么确认内核真的支持

```bash
# 1) 匹配器已注册（会报集合不存在，这正说明子系统在工作）
adb shell su -c 'iptables -A INPUT -m set --match-set nosuchset src -j DROP'
# → Set nosuchset doesn't exist.

# 2) 配置项数量
adb shell su -c 'zcat /proc/config.gz | grep -c "^CONFIG_IP_SET"'
# → 18
```

#### 想真的用 ipset

自己推一个 `ipset` 二进制到 `/data/local/tmp/`，或者用带 ipset 的
Magisk / KSU 模块。这是用户态工具缺失，不是内核问题。

---

## 第五部分：验证方法汇总

### 5.1 刷前必须做的三项检查

```bash
# 1. 版本串
strings out/arch/arm64/boot/Image | grep -m1 '6.6.118'
# 必须是 6.6.118-android15-8-o-4k，不能有 -g 或 +

# 2. ABI 门禁
bash abi-gate.sh out/vmlinux.symvers /tmp/mods
# 必须 PASS，本次固件 1082/1082，module_layout = 0x4e276f37

# 3. 镜像结构
python3 - <<'PY'
import struct
d = open('boot-new.img','rb').read()
print('总大小  :', len(d), '（应为 100663296）')
print('magic   :', d[:8])
print('kernel  :', struct.unpack('<I', d[8:12])[0])
print('footer  :', d[-64:-60], '（应为 AVBf）')
orig = struct.unpack('>Q', d[-64+12:-64+20])[0]
vboff= struct.unpack('>Q', d[-64+20:-64+28])[0]
print('orig_sz :', orig)
print('vb_off  :', vboff)
print('两者相等:', orig == vboff)
PY
```

### 5.2 刷后功能验收（主动触发，不是只看配置）

光看 `/proc/config.gz` 说明不了问题。必须**主动触发**每个功能：

| 功能 | 验证命令 | 期望 |
| --- | --- | --- |
| BBG | 见下方"BBG 的正确测法" | `Operation not permitted` + dmesg 有 deny 记录 |
| BBG LSM | `cat /sys/kernel/security/lsm` | 含 `baseband_guard` |
| ipset | `su -c 'iptables -A INPUT -m set --match-set nosuchset src -j DROP'` | `Set nosuchset doesn't exist`（= 子系统在工作） |
| ip6 NAT | `su -c 'ip6tables -t nat -A POSTROUTING -j MASQUERADE'` | 成功 |
| TTL | `su -c 'iptables -t mangle -A POSTROUTING -j TTL --ttl-set 64'` | 成功 |
| HL | `su -c 'ip6tables -t mangle -A POSTROUTING -j HL --hl-set 64'` | 成功 |
| BBR3 | `su -c 'sysctl -w net.ipv4.tcp_congestion_control=bbr3'` | 成功 |
| BBR3 列表 | `cat /proc/sys/net/ipv4/tcp_available_congestion_control` | 含 `bbr3` |
| ntsync | 跑 `tools/ntsync_test` | 返回有效 fd |
| 命名空间 | `ls /proc/self/ns/` | 10 个全在 |
| HMBIRD | `echo 1 > /proc/hmbird_sched/scx_enable` | dmesg 出现 `enabled finished` |
| SUSFS | `su -c 'cat /proc/self/attr/current'` | `u:r:ksu:s0` |

#### BBG 的正确测法（别踩这个假阳性坑）

**错误测法**：

```bash
adb shell su -c 'dd if=/dev/zero of=/dev/block/by-name/modem bs=1 count=1'
# 输出：1 bytes copied
```

看到成功就以为 BBG 没生效？**其实是被测对象错了。**
OnePlus 13 的 by-name 目录里**没有 `modem` 这个名字**，
只有 `modem_a` / `modem_b`。`dd` 的 `of=` 指向一个不存在的路径时，
内核会在 `/dev/block/by-name/` 下**新建一个普通文件**并写进去，
这跟分区保护毫无关系。而且这个误建的文件会污染 by-name 目录，
测完要删掉：

```bash
adb shell su -c 'ls -l /dev/block/by-name/modem && rm -f /dev/block/by-name/modem'
```

**正确测法 A（最安全，推荐）**——用 loop 设备：

```bash
adb shell su -c 'dd if=/dev/zero of=/data/local/tmp/t.img bs=1M count=4'
adb shell su -c 'L=$(losetup -f --show /data/local/tmp/t.img); echo $L; echo $L > /data/local/tmp/loop'
adb shell su -c 'dd if=/dev/zero of=$(cat /data/local/tmp/loop) bs=1 count=1 conv=notrunc'
# 期望：dd: ... write error: Operation not permitted
adb shell su -c 'dmesg | grep baseband_guard | tail -2'
# 期望：baseband_guard: deny write to protected partition dev=7:xxx path=/dev/block/loopXX ...
adb shell su -c 'losetup -d $(cat /data/local/tmp/loop); rm -f /data/local/tmp/t.img /data/local/tmp/loop'
```

**正确测法 B（真实分区，零风险，证据最硬）**——写到"分区末尾再往后一个扇区"：

```bash
# modem_a 大小 367001600 = 716800 个 512B 扇区，seek 到 716800 就是越界
adb shell su -c 'dd if=/dev/zero of=/dev/block/by-name/modem_a bs=512 count=1 seek=716800 conv=notrunc'
# 期望：dd: ... write error: Operation not permitted     ← BBG 拦下来了

# 对照：boot_a 在 allowlist 里，同样的越界写不会被 BBG 拦，只会越界
adb shell su -c 'dd if=/dev/zero of=/dev/block/by-name/boot_a bs=512 count=1 seek=196608 conv=notrunc'
# 期望：dd: ... write error: No space left on device     ← 说明 BBG 放行了
```

两种情况都**不会写入任何字节**：BBG 生效时在 write 前就返回 `EPERM`；
BBG 不拦时内核也会因为越界返回 `ENOSPC`。这是唯一能"证明 BBG 真的在拦"
又完全不动数据的测法。实测输出：

```text
modem_a : write error: Operation not permitted      ← 被 BBG 拒绝
boot_a  : write error: No space left on device      ← 被 BBG 放行
dmesg   : baseband_guard: deny write to protected partition dev=8:70
          path=/dev/block/sde6 pid=3909 comm=dd
```

> 注意 1：BBG 的拦截点在 `file_permission` 的 **write** 上，不在 `open` 上。
> 所以"能不能打开"测不出来，必须真的发起一次写。
>
> 注意 2：BBG 只对 **ksu / su / magisk 域**生效
> （`current_process_trusted()` 为假时直接放行）。
> 必须用 `su -c` 触发，用普通 `adb shell`（shell 域）测是测不出来的。

### 5.3 稳定性测试

```bash
# 8 线程满核 40 秒
adb shell 'for i in 1 2 3 4 5 6 7 8; do (while :; do :; done) & done; sleep 40; kill %1 %2 %3 %4 %5 %6 %7 %8'

# 检查真故障计数
adb shell su -c 'dmesg | grep -cE "Unable to handle|Internal error|Kernel panic|soft lockup|RCU stall"'
# 期望：0
```

实测：CPU 峰值 50.7°C，GPU 45.5°C，0 故障，loadavg 正常回落。

---

## 第六部分：一张表总结所有坑

| # | 坑 | 类型 | 后果 | 关键动作 |
| --- | --- | --- | --- | --- |
| 1 | 用 Bazel 编纯 GKI 目标 | 致命 | 卡第一屏 | 从原厂 boot.img 提取 config |
| 2 | 用宿主 clang 跑 savedefconfig | 静默 | CFI/SCS 静默丢失 | 用 prebuilts clang-r510928 |
| 3 | 版本串带 `-g<sha>` 或 `+` | 静默 | 路径/驱动字符串对不上 | 改 `setlocalversion` 最后一行 |
| 4 | `CONFIG_SYSVIPC` 直接加成员 | 致命 | task_struct 错位 | 用 KABI 槽位 6/7/8 |
| 5 | `ANDROID_KABI_RESERVE(1)` 被占用 | 致命 | 编译冲突 | 从 2 往后找空的 |
| 6 | `TRIM_UNUSED_KSYMS=y` | 致命 | 模块缺符号 | 设为 n |
| 7 | `BBG_BLOCK_BOOT=y` | 致命 | 刷不了内核 | 设为 n |
| 8 | `TCP_CONG_BBR3` 被静默丢弃 | 静默 | 没有 bbr3 | 同时开 `TCP_CONG_ADVANCED` |
| 9 | `xt_TTL.c` 不存在 | 静默 | 找不到 TTL | 用 `NETFILTER_XT_TARGET_HL` |
| 10 | IPv6 MASQUERADE 缺 NAT | 静默 | 规则加不上 | 同时开 `IP6_NF_NAT` |
| 11 | ipset 只开 `CONFIG_IP_SET` | 静默 | 集合类型不支持 | 开全部子项 |
| 12 | 机械盘 `-j12` | 环境 | 随机编译失败 | `-j6` + 重试 |
| 13 | dpkg 中断 | 环境 | apt 装不了 | `dpkg --configure -a` |
| 14 | vendor_boot 用 lz4 legacy | 环境 | 解不开 | `lz4 -d -c` |
| 15 | system_dlkm 是 erofs | 环境 | debugfs 打不开 | `fsck.erofs --extract` |
| 16 | `Numbersf/BakaSU` 已 404 | 环境 | clone 失败 | 用 `Baka-SU/BakaSU` main |
| 17 | 复制 BakaSU 带走了 `.git` | 环境 | 版本号算错 | `rm -rf .git` + 写死 |
| 18 | `camera.ko` 的 WARNING | 判断 | 误以为坏了 | 无视（WARN_ON_ONCE） |
| 19 | `Unbalanced IRQ` | 判断 | 误以为坏了 | 无视（qca_cld3 已知） |
| 20 | `cpudmof` 常驻 D 状态 | 判断 | 误以为死锁 | 无视，别关 HUNG_TASK |
| 21 | `sched_penalty` 不是 HMBIRD | 判断 | 找错节点 | HMBIRD 在 `/proc/hmbird_sched/` |
| 22 | HMBIRD 默认 `scx_enable=0` | 判断 | 误以为没编进去 | 手动写 1 验证 |
| 23 | toybox `unshare` 限制 | 判断 | 误以为缺命名空间 | 看 `/proc/self/ns/` |
| 24 | CRC 带 `0x` 前缀 | 判断 | 几千个假 mismatch | 归一化后比较 |
| 25 | 门禁只查 vendor_dlkm | 判断 | 776 个假 unresolved | 三个分区都查 |
| 26 | AVB footer `orig_size` | 致命 | fastboot 拒绝 | 同步到 `vbmeta_offset` |
| 27 | 补丁是 CRLF 行尾 | 环境 | 全部 hunk reject | 转 LF + `.gitattributes -text` |
| 28 | 往 `by-name/modem` 写成功 | 判断 | 误以为 BBG 失效 | 该名字不存在，会建普通文件 |
| 29 | `ipset` 命令不存在 | 判断 | 误以为内核缺功能 | 系统没带用户态工具 |
| 30 | 进 fastboot 后才备份 boot | 环境 | 备份必然失败 | 重启前先在 adb 里备份 |
| 31 | 进度条分母用源码文件数 | 环境 | 进度显示 8% 卡住 | 用实测编译单元数 |
| 32 | 以为 vermagic 决定模块能否加载 | 判断 | 归因错误 | `MODVERSIONS=y` 时只比后半段 |
| 33 | SUSFS 补丁打一半失败没还原 | 致命 | 回退时在脏树上重试，必然全失败 | 失败后 `git checkout` + 删新建文件 |
| 34 | 用 `--depth=1` clone SUSFS 却想回退 | 环境 | `HEAD~1` 不存在，退不动 | `SUSFS_CLONE_DEPTH=0`（自动加余量） |
| 35 | `--skip-sync` 重跑时重复打 SUSFS | 环境 | 第二个 hunk 全部 reject | 先反向 dry-run，已打上就跳过 |
| 36 | 诊断脚本自己吃掉 30% CPU | 诊断 | 把"幽灵进程"当成发热元凶 | 测之前先 `pkill -9 -f dev_`；改用 `top -H` |
| 37 | 用贪婪正则解析 `/proc/<pid>/stat` | 诊断 | comm 含空格/括号时字段错位，统计全 0 | 用 `${line##*) }` 按最后一个 `)` 切 |
| 38 | 跑着 `dumpsys meminfo` 看换页 | 诊断 | 900–1800 页/秒，误判内存不足 | 只读 `/proc`；判断内存看 PSI，不看换页数 |
| 39 | 用 `uname -r` 判断跑的是哪个内核 | 诊断 | SUSFS 伪装后认错内核 | 看 `/proc/version` 编译时间 + `zram0/comp_algorithm` |
| 40 | 以为 ZRAM 是自编内核加的 | 诊断 | 归因错误 | `config` 与原厂 diff，ZRAM 段零差异 |
| 41 | 编 `zram.ko` 想换压缩算法 | 致命 | 不生效 / 和 OPLUS 模块抢 zram0 | 算法编进 Image，只改 sysfs（9.1） |
| 42 | 模块脚本里 `swapon -p` | 静默 | BusyBox 不支持 `-p`，swap 永远挂不上 | 显式用 `/system/bin/swapon`（9.2） |
| 43 | 开机一次性设 zram 算法 | 静默 | `mmd_setup` 随后覆盖，swap 掉了 | 用看门狗盯 3 分钟（9.3） |
| 44 | 升级 SUSFS 时重打整份补丁 | 致命 | 代码被插两遍，`redefinition` | 只覆盖三个私有文件（9.10） |
| 45 | `strings Image \| grep -qx lz4kd` | 判断 | 永远匹配不到，误报"没编进去" | 用 `nm vmlinux` + `grep -a`（9.12） |
| 46 | 把自编内核命名成 `boot_backup_stock` | **致命** | 救砖时刷的是自编内核，救不回来 | 按 banner 校验 `kleaf@build-host`（9.13） |
| 47 | `zram.sh` 在第 7 步才 source，第 1 步就调用 | 静默 | 摘要少一行，看不出 ZRAM 开没开 | 三个 source 提到环境检查之前（9.14） |
| 48 | 用 `getprop verifiedbootstate` 判断是否解锁 | 判断 | SUSFS 伪装成 green，误以为没解锁 | 看 `fastboot getvar unlocked`，或"能刷就是解锁了"（9.15） |
| 49 | 用"dd 有没有报错"判断 BBG 是否生效 | 判断 | 报错是 EPERM 不是 EACCES，grep 匹配不到，结论反了 | 比写前/写后的 SHA256（9.16） |
| 50 | `su -c 'dd ... of=/sdcard/x.img'` | 静默 | ksu 域下 /sdcard 链断，备份静默失败 | 用 `/data/local/tmp`（9.17） |

---

## 第七部分：SUSFS 自动回退的实现细节

这一节写给"想知道脚本到底怎么退"的人。云端 `A_lvdao_gki` 的 `SUSFS_META`
就是这个语义：**默认跟上游最新，出问题才往回退**。

### 7.1 三个阶段的回退

```
阶段 1（打补丁）   dry-run 不通过 → HEAD~1，最多 SUSFS_MAX_ROLLBACK 次
阶段 2（编译）     能打上但编不过 → 继续 HEAD~1（这时才会发现上游改了内核内部接口）
阶段 3（兜底）     上游全退完还不行 → patches/ 里的快照
```

阶段 2 很关键：补丁"能打上"只代表文本能对齐，不代表能编译。
上游 SUSFS 经常跟着 KernelSU 的接口一起改，`ksu_handle_*` 少一个就会报未定义。

### 7.2 为什么必须还原源码树

`patch` 不是原子的。一个补丁里有 27 个文件，打到第 20 个失败时，
前 19 个已经改完了。如果不还原：

- 回退到 `HEAD~1` 再打，前 19 个文件会变成"重复应用" → 全部 reject
- 你会看到"明明退了一版还是打不上"，其实是自己把自己弄脏了

脚本的做法：

```bash
# 1. 补丁里 +++ b/ 列出的文件 → git checkout 还原
# 2. 补丁里 --- /dev/null 新建的文件 → 删掉
# 3. .rej / .orig → 删掉
```

只碰这个补丁涉及的文件，不动源码树里其他改动。

### 7.3 验证回退真的生效

```bash
# 打完补丁后，反向 dry-run 应该"全部通过"
cd /work/oneplus13/kernel_platform/common
patch -p1 -F 3 --forward --dry-run --reverse < \
  /work/oneplus13/.susfs-src/kernel_patches/50_add_susfs_in_gki-android15-6.6.patch
# 期望：checking file ... （没有任何 "hunk ignored"）
```

反向 dry-run 能过 = 补丁确实完整应用了，没漏 hunk、没被 fuzz 弄丢上下文。

### 7.4 实测记录（2026-12-01）

```text
上游 HEAD            27dd26e1  (v2.4.0, 2026-11-28)
补丁行数             3422
正向 dry-run          通过
真打                  通过（27 个文件）
反向 dry-run          通过
产物                  CONFIG_KSU_SUSFS=y，11 个 SUSFS 子项全 =y
```

---

## 第八部分：发热诊断 —— 三个把自己骗了的测量坑

这一部分不是编译坑，是**诊断坑**。如果你按常规方法测「谁在吃 CPU」，
大概率会得出完全错误的结论，因为测量工具本身就在制造假象。

### 8.1 坑一：采样脚本自己吃掉 30% CPU

**现象**：设备空闲时 `top` 显示有个 `sh` 进程占 29.9%，而且它没有 cmdline，
看起来像"幽灵进程"。

**真相**：那是诊断脚本自己。

```bash
# 典型的有毒写法
snap() {
	for p in /proc/[0-9]*; do
		line=$(cat "$p/stat")
		comm=$(printf '%s' "$line" | sed 's/^[0-9]* (\(.*\)) .*/\1/')
		rest=$(printf '%s' "$line" | sed 's/^[0-9]* (.*) //')
		...
	done
}
while true; do snap; sleep 3; done
```

Android 上通常有 700–1200 个进程。每轮要 fork 出 2 个 `sed`，
再加 `cat`，就是 2000+ 次进程创建。每 3 秒一轮，CPU 直接被吃掉三成。

**教训**：诊断「谁在烧 CPU」之前，先确认自己的脚本不在烧 CPU。

```bash
# 停掉所有自己放的采样器
su -c 'pkill -9 -f bootwatch; pkill -9 -f dev_'
```

替代方案：直接用 toybox 的 `top`，它读 `/proc` 是 C 实现，没有 fork 开销。

```bash
top -H -b -n 1 -m 20 -o PID,TID,USER,RES,S,%CPU,CMDLINE
```

### 8.2 坑二：`/proc/<pid>/stat` 的 comm 字段会骗你

`/proc/<pid>/stat` 的格式是：

```
pid (comm) state ppid ... utime stime ...
```

`comm` 最长 15 字节，**可以包含空格和括号**。真实例子：

```
32397 (kworker/4:0-events) S 2 ...
1439 (crtc_commit:210) S 2 ...
```

如果你用贪婪正则：

```bash
rest=$(sed 's/^[0-9]* (.*) //' <<< "$line")
```

`.*` 会一路吃到**最后一个** `) `。大多数时候没问题，但只要 comm 里带括号
（比如 `(sd-pam)`、`(cpudmof/0-7)`），字段就会错位，
算出来的 utime/stime 完全是垃圾。

**正确写法**：按**最后一个** `)` 切。

```bash
line=$(cat "$t/stat")
rest=${line##*) }        # 删掉最后一个 ") " 及之前的所有内容
set -- $rest
# $1=state  $2=ppid  ...  $12=utime  $13=stime
```

或者干脆用 awk 的 `substr` 配合 `match`：

```bash
awk '{ i=match($0, /\) [A-Z] /); rest=substr($0, i+2); split(rest, a, " ");
       print $1, a[1], a[12], a[13] }' /proc/$pid/stat
```

**验证方法**：拿一个你知道在忙的进程，用 `top -H` 和你的脚本对比，
数字应该接近。差一个数量级就是解析错了。

### 8.3 坑三：`dumpsys meminfo` 会自己制造换页

**现象**：`pswpout` 每秒 900–1800 页，看起来"内存严重不足"。

**真相**：`dumpsys meminfo` 要遍历所有进程的页表来算 PSS，
这个动作本身就会把大量页换进来再换出去。

实测对比（同一台机器、同一时刻）：

| 测量方式 | pswpout/s | MemAvailable |
| --- | --- | --- |
| 跑着 `dumpsys meminfo` | 900–1810 | 10.4 GB |
| 只读 `/proc` | 600–630 | 10.4 GB |

注意 `MemAvailable` 两种情况下都稳定在 10 GB —— 说明**根本没有内存压力**，
那 600 页/秒是 ColorOS 自己的后台回收（`oplus_bsp_zram_opt` 的动态阈值在起作用）。

**判断内存是否真的紧张，看 PSI，不要看换页数**：

```bash
cat /proc/pressure/memory
# some avg10=0.00 avg60=0.00 avg300=0.00   <- 0 就是没压力
```

`some` 表示"至少有一个任务因为内存而停顿的时间占比"。
长期 0.00 就说明内核没有因为缺内存让任何人等过。

### 8.4 坑四：`uname -r` 不能用来判断跑的是哪个内核

开了 SUSFS 的 `CONFIG_KSU_SUSFS_SPOOF_UNAME` 之后：

```bash
$ uname -r
6.6.118-android15-8-gc4127a25dcf3-ab15863337-4k      # 假的

$ cat /proc/version
Linux version 6.6.118-android15-8-o-4k (builder@builder) ... #1 SMP PREEMPT Tue Dec 1 09:49:59 HKT 2026
```

`uname` 被伪装成上游的随机串，`/proc/version` 才是真的。

**可靠的身份判断**：

1. `/proc/version` 里的编译时间戳 + `(builder@builder)`（脱敏后的 builder 名）
2. `/sys/block/zram0/comp_algorithm` 里有没有 `lz4k`（有 = 打过 SukiSU zram 补丁）
3. `zcat /proc/config.gz | grep <某个你改过的 CONFIG_>`

### 8.5 一张表：这次排除掉的怀疑

| 怀疑 | 怎么排除的 | 结论 |
| --- | --- | --- |
| ZRAM 是自编内核加的 | `config` 与原厂逐行 diff，ZRAM 段零差异 | 否 |
| 内存不足 | `MemAvailable` 10.4 GB，PSI 0.00 | 否 |
| `athena:pinner` 锁 2 GB | 原厂同样锁，且内存充裕 | 否 |
| SUSFS uid filter 开销 | 内核里是 RCU bitmap，O(1)，只在 `ioprio`/`setpriority` 调用 | 否 |
| HMBIRD 调度器 | `/sys/kernel/sched_ext/` 不存在，只有 `scx_debug=8` | 未启用 |
| moka 拆温控 | 用户此前长期使用无异常 | 不是本轮原因 |
| 采样脚本 | 停掉后 CPU 立刻从 40% 降到 8% | **是它** |

---

## 第九部分：ZRAM / Re-Kernel / 版本串（2026-12-03 新增）

### 9.1 坑：以为要编 `zram.ko` 刷进去

**现象**：想给一加 13 换 lz4kd 压缩算法，按别的机型教程编了个 `zram.ko`，
刷进去要么不生效，要么和系统抢 zram0。

**根因**：一加 13 的 `/dev/zram0` **不是**通用 `zram.ko` 创建的。
`/vendor_dlkm/lib/modules/` 里只有：

```
oplus_bsp_hybridswap_zram.ko   ← 真正创建 /dev/zram0
oplus_bsp_zram_opt.ko
oplus_bsp_zsmalloc.ko
```

通用 `zram.ko` / `zsmalloc.ko` 在 `system_dlkm` 里，但 `modules.load` 根本没加载它们。

**验证命令**：

```bash
adb shell "su -c 'ls /vendor_dlkm/lib/modules/ | grep -i zram'"
adb shell "su -c 'grep -n \"^zram\" /vendor_dlkm/lib/modules/modules.load'"   # 无输出
adb shell "su -c 'cat /proc/modules | grep -i zram'"                          # 只有 oplus_bsp_hybridswap_zram
```

**解法**：不要出 `.ko`。OPLUS 模块的 `zcomp_available_algorithm()` 只调用
`crypto_has_comp()`，所以把 lz4kd 编进 Image（`CONFIG_CRYPTO_LZ4KD=y`）就够了，
开机后 `echo lz4kd > /sys/block/zram0/comp_algorithm` 直接可用。

### 9.2 坑：`swapon -p` 报 `invalid option -- p`

**现象**：

```
swapon: invalid option -- p
BusyBox v1.36.1.1 topjohnwu (2024-10-06 ...) multi-call binary.
Usage: swapon [-a] [-e] [-d[POL]] [DEVICE]
```

算法切对了，但 `/proc/swaps` 永远是空的。

**根因**：KernelSU 的 `service.sh` 里 `PATH` 最前面是 `/data/adb/ksu/bin`，
`swapon` 解析到 BusyBox 的 applet，而 BusyBox 的 `swapon` **不支持 `-p`**。
（toybox 的 `/system/bin/swapon` 支持。）

这个坑特别阴，因为**同样的脚本换个环境可能就成功了** —— 早期一版碰巧
用了 toybox，看起来「已经好了」，实际是运气。

**解法**：显式指定 toybox，并做能力探测：

```sh
TOYBOX=/system/bin/toybox
if "$TOYBOX" swapon --help 2>&1 | grep -q -- '-p'; then
    "$TOYBOX" swapon -p "$PRIO" /dev/block/zram0
else
    swapon /dev/block/zram0        # 至少把 swap 挂上
fi
```

**验证**：

```bash
adb shell "su -c '/system/bin/swapon --help | head -3'"
# usage: swapon [-d] [-p priority] filename
```

### 9.3 坑：开机时系统自己会抢 zram

**现象**：模块的 `service.sh` 里明明切好了，开机后 `cat comp_algorithm`
算法是对的，但 `/proc/swaps` 空；或者过一会儿算法又被改回 `lzo-rle`。

**根因**：系统自己的 `mmd_setup` 在开机过程中会执行
`swapoff → reset → 设算法 → swapon`。如果模块动手太早，
系统随后把设置覆盖掉，结果就是「算法对了但 swap 没挂」。

**解法**：不要一次性设置，用**看门狗**：

```sh
# 等系统启动完成
while [ "$(getprop sys.boot_completed)" != "1" ]; do sleep 1; done
sleep 10

# 盯 3 分钟，只要状态不对就补一次
stable=0
while [ $n -lt 36 ]; do
    fix_state
    [ $? -eq 0 ] && stable=$((stable+1)) || stable=0
    [ $stable -ge 5 ] && exit 0     # 连续 5 次正确（约 25 秒）才收工
    n=$((n+1)); sleep 5
done
```

**日志一定要留**：`/data/local/tmp/zram-algo.log`。
早期版本日志被 `2>/dev/null` 吞掉，排查时完全瞎。

### 9.4 坑：`setlocalversion` 里有两个 `echo`，别用正则全文件替换

**现象**：改内核版本串后缀，改完 `git diff` 发现
`scripts/setlocalversion` 的函数体被改坏了，或者 `fi` 不见了。

**根因**：这个文件里有两处 `echo`：

1. 文件**最后一行**的 `echo "6.6.118-android15-8-o-4k-Lvdao"`（要改的）
2. 函数体内部（约第 116 行）的 `echo "+"`（不能动的）

用 `sed -i 's/echo ".*"/.../'` 这种全文件正则会同时命中两处。

**解法**：只替换最后一行，并且做幂等判断：

```sh
SLV="$C/scripts/setlocalversion"
WANT="6.6.118-android15-8-o-4k"
if [ "$(tail -1 "$SLV")" = "echo \"$WANT\"" ]; then
    :                                    # 已经是目标值
else
    printf '\necho "%s"\n' "$WANT" >> "$SLV"
fi
```

**为什么这个坑致命**：版本串多一个 `-Lvdao`，1080 个厂商模块的 vermagic
就对不上，**直接卡第一屏**。而 ABI 门禁只比 CRC，**查不出这个差异**。

**验证**：

```bash
tail -3 kernel_platform/common/scripts/setlocalversion
# 期望最后一行是 echo "6.6.118-android15-8-o-4k"

strings out/arch/arm64/boot/Image | grep -m1 'Linux version'
# 期望：Linux version 6.6.118-android15-8-o-4k
```

### 9.5 坑：`CONFIG_REKERNEL=m` 出不来 `rekernel.ko`

**现象**：把 Re-Kernel 的 Kconfig 改成 `tristate`、配置写 `=m`，
编完 `find . -name 'rekernel.ko'` 什么都没有；或者编出来了但 `insmod` 报
`version magic '6.6.118-android15-8-o-4k-Lvdao' should be '6.6.118-android15-8-o-4k'`。

**根因**：

1. 上游 `LKM-Source/Kconfig` 写的是 `bool`，`=m` 也只编成 built-in
2. 自己编的 `.ko` 的 vermagic 带上了 `-Lvdao`，与内核的 `-4k` 不符

**解法**：直接 `CONFIG_REKERNEL=y` 编进 Image。

```make
# drivers/rekernel/Makefile
obj-$(CONFIG_REKERNEL) += rekernel.o
```

**验证**：

```bash
adb shell "su -c 'grep -c rekernel /proc/kallsyms'"     # 期望 18
```

### 9.6 坑：`uname -r` 显示原厂串，以为刷回原厂了

**现象**：明明刷了自编内核，`adb shell uname -r` 却显示
`6.6.118-android15-8-gc4127a25dcf3-ab15863337-4k`（原厂串）。

**根因**：`device_faker` 模块 / SUSFS 的 `SPOOF_UNAME` 会在**非 root shell**
里伪装 `uname`。这不是刷机失败。

**可靠判断（三条一起看）**：

```bash
adb shell "su -c 'cat /proc/version'"
# → Linux version 6.6.118-android15-8-o-4k (builder@builder) ... #8 ...

adb shell "su -c 'dd if=/dev/block/by-name/boot_a of=/data/local/tmp/b.img bs=1M'"
adb pull /data/local/tmp/b.img
# 与 out/boot-*.img 比 SHA256

adb shell "su -c 'grep -c rekernel /proc/kallsyms'"
```

### 9.7 坑：`/proc/config.gz` 有时在、有时不在

**现象**：`zcat /proc/config.gz` 有时报 `No such file or directory`，
以为内核配置没编进去。

**根因**：取决于 `CONFIG_IKCONFIG_PROC`。原厂 A17 的 config 里它是 `=y`
（`stock17_config.txt:164`），所以**只要配置基线是从原厂 boot 提的，这个文件就一定在**。
报"不存在"通常是下面两种：

1. 用了 Bazel 的纯 GKI 配置（`//common:kernel_aarch64`），那份没开
2. 配置基线没抄全，`savedefconfig` 把它优化掉了

**当前设备（`20261203-0138`）实测存在**，7860 行，和 `out/config-20261203-0138.txt`
**逐行零差异**：

```bash
adb shell "su -c 'zcat /proc/config.gz'" > dev.config
diff out/config-20261203-0138.txt dev.config && echo "配置一致"
```

**如果确实没有**，替代方案：

| 想查什么 | 用什么 |
| --- | --- |
| 编译时的完整配置 | `out/.config` 或打包时导出的 `config-<时间>.txt` |
| 某个功能有没有编进去 | `/proc/kallsyms` 搜符号、`/proc/crypto`、`/proc/hmbird_sched/` |
| 算法 | `cat /sys/block/zram0/comp_algorithm` |
| 内核真实身份 | `cat /proc/version` |

### 9.8 坑：ZRAM 模块打包用相对路径，zip 报 `No such file or directory`

**现象**：

```
zip I/O error: No such file or directory
zip error: Could not create output file (out/ZRAM_lz4kd_xxx.zip)
```

**根因**：打包阶段会 `cd "$STAGE"` 进临时目录，此时相对路径 `out/...` 指向了
临时目录下的 `out/`，不存在。这个问题和内核编译无关，但打包任何 KernelSU
模块时都可能遇到。

**解法**：进临时目录之前把输出目录转成绝对路径：

```sh
mkdir -p "$OUTDIR"
OUTDIR="$(cd "$OUTDIR" && pwd)"
```

### 9.9 坑：SUSFS 停在 v2.3.0，BakaSU 新版编不过

**现象**：

```
../drivers/kernelsu/supercall/dispatch.c:1121:10: error:
    use of undeclared identifier 'CMD_SUSFS_SET_SUS_PATH_UID_FILTER'
```

编译日志里还能看到：

```
-- SUSFS_VERSION: v2.3.0
```

**根因**：BakaSU 从 35291 起，`dispatch.c` 里直接用
`CMD_SUSFS_SET_SUS_PATH_UID_FILTER`。这个常量是 **SUSFS v2.4.0** 才加的
（`#define CMD_SUSFS_SET_SUS_PATH_UID_FILTER 0x55554`）。

而源码树里的 `include/linux/susfs_def.h` 还是 v2.3.0，只有
`CMD_SUSFS_SET_PRIORITY_UID_FILTER 0x60030`，没有 `0x55554`。

**为什么脚本没自动升级**：`susfs_looks_applied()` 当时只检查
「`fs/susfs.c` + 两个头文件在不在」，三个文件都在就认为"已经打好了"，
直接 `跳过重复打补丁`。于是永远停在旧版。

**解法（脚本已修）**：

1. `susfs_looks_applied()` 增加**版本比较**：树里的版本必须 >=
   `patches/` 快照的版本
2. 对 2.4.0+ 额外抽查 `CMD_SUSFS_SET_SUS_PATH_UID_FILTER` 是否存在
3. 版本不够时走 `susfs_upgrade_in_place()`：只覆盖 SUSFS 三个私有文件，
   再用 `patch --forward` 补缺失的 hook

**手工修法**（脚本失效时）：

```bash
C=/work/oneplus13/kernel_platform/common
SNAP=/path/to/oneplus13-tutorial/patches/susfs4ksu

cp -f $SNAP/include/linux/susfs.h     $C/include/linux/susfs.h
cp -f $SNAP/include/linux/susfs_def.h $C/include/linux/susfs_def.h
cp -f $SNAP/fs/susfs.c                $C/fs/susfs.c

grep -m1 SUSFS_VERSION $C/include/linux/susfs.h
# 期望：v2.4.0
grep CMD_SUSFS_SET_SUS_PATH_UID_FILTER $C/include/linux/susfs_def.h
# 期望：#define CMD_SUSFS_SET_SUS_PATH_UID_FILTER 0x55554
```

### 9.10 坑：升级 SUSFS 时重打整份补丁 → 代码被插两遍

**现象**（这是 2026-12-03 真实踩到的，不是推演）：

在 2.3.0 的树上想升到 2.4.0，先覆盖了三个私有文件，又跑了一遍
`patch --forward` 打整份补丁。结果编译报：

```
fs/namei.c:1767:7:  error: redefinition of 'found_sus_path'
fs/namei.c:1779:1:  error: redefinition of label 'retry'
fs/readdir.c:314:22: error: duplicate member 'sb'
fs/readdir.c:377:1:  error: redefinition of label 'orig_flow'
security/selinux/hooks.c:6823:12: error: redefinition of 'susfs_selinux_setprocattr'
```

**根因**：`--forward` 只对「能精确匹配到已应用状态」的 hunk 生效。
2.3.0 已经改过这些文件，行号漂移了几百到上千行，`patch` 找不到完全匹配的
反向上下文，就当成"没打过"——**再插一遍**。

**证据**：`git diff --stat fs/namei.c` 显示插入 342 行（正常应该是 ~171 行，
正好两倍）。

**解法**：

1. **不要重打整份补丁。** 升级只需要覆盖 SUSFS 自己的三个文件：
   `fs/susfs.c`、`include/linux/susfs.h`、`include/linux/susfs_def.h`。
   这三个文件里就有 `sus_path_uid_filter` 的全部实现，
   而各 hook 点的调用代码在 2.3.0 时就已经打进去了。
2. 如果已经插重了，用备份 diff 精确恢复：

```bash
cd /work/oneplus13/kernel_platform/common

# ① 把补丁碰过的文件全部还原成原厂
awk '/^\+\+\+ b\// { sub(/^\+\+\+ b\//,""); print }' \
    /path/to/50_add_susfs_in_gki-android15-6.6.patch | sort -u |
while read -r f; do git checkout -- "$f"; done

# ② 从备份 diff 里抽出这些文件的 hunk，重新应用
python3 - <<'PY'
import re
want = set(open('/tmp/touched.txt').read().split())
text = open('/work/lz4kd-backup/before-susfs24-0058.diff').read()
out = [p for p in re.split(r'(?m)^(?=diff --git )', text)
       if (m := re.match(r'diff --git a/(\S+) b/(\S+)', p)) and m.group(2) in want]
open('/tmp/restore.patch','w').write(''.join(out))
PY

patch -p1 --forward < /tmp/restore.patch
```

3. **验证计数回到正常值**：

```bash
grep -c susfs fs/namei.c                        # 21
grep -c susfs fs/readdir.c                      # 7
grep -c susfs_selinux_setprocattr security/selinux/hooks.c   # 2
```

### 9.11 坑：`patch --dry-run` 报 FAILED，其实 hook 已经在

**现象**：在已经打过旧版 SUSFS 的树上，用 2.4.0 补丁做 dry-run：

```
checking file fs/namei.c
7 out of 22 hunks FAILED
checking file security/selinux/hooks.c
1 out of 5 hunks FAILED
```

看起来像补丁打不上，但实际检查源码：

```bash
grep -c susfs fs/namei.c          # 21
grep -n susfs_open_redirect_spoof fs/namei.c   # 在
grep -n handle_selinux_setprocattr security/selinux/hooks.c  # 在
```

**根因**：旧版补丁已经改过这些文件，行号整体漂移了几百到上千行。
`patch` 找不到完全匹配的上下文就报 FAILED，但这些改动**已经在文件里了**。
这是典型的**假阳性**。

**怎么判断真假**：

| 判断方式 | 说明 |
| --- | --- |
| 看 `.rej` 内容 | 如果 `.rej` 里的 `+` 行在源文件里已经存在 → 假阳性 |
| 直接 grep 功能符号 | 比如 `susfs_open_redirect_spoof`、`handle_selinux_setprocattr` |
| 编译 + 运行验证 | 最终以 `susfs_set_sus_path_uid_filter` 能否工作为准 |

**解法**：不要因为 dry-run 报 FAILED 就放弃。先覆盖 SUSFS 三个私有文件，
再用 `patch --forward` 打（已应用的 hunk 会自动跳过），最后清理 `.rej`：

```bash
patch -p1 -F 3 --forward < 50_add_susfs_in_gki-android15-6.6.patch || true
find . -name '*.rej' -newermt '-5 minutes' -delete
find . -name '*.orig' -newermt '-5 minutes' -delete
```

**关键校验**（这三个都在才算真成功）：

```bash
grep -c CMD_SUSFS_SET_SUS_PATH_UID_FILTER include/linux/susfs_def.h   # ≥1
grep -c susfs_set_sus_path_uid_filter fs/susfs.c                       # ≥1
grep -c CMD_SUSFS_SET_SUS_PATH_UID_FILTER drivers/kernelsu/supercall/dispatch.c  # ≥1
```

### 9.12 坑：`strings Image | grep -qx lz4kd` 永远匹配不到

**现象**：每次打包都报

```
Image 里缺少算法: lz4kd
Image 里没找到 Re-Kernel 的启动字符串
```

但实际查一下，两个都编进去了：

```bash
nm out/vmlinux | grep -c lz4kd        # 49
nm out/vmlinux | grep -c rekernel     # 18
grep -a lz4kd out/arch/arm64/boot/Image | head -1   # 有
```

**根因**：原来的检测写成

```sh
strings Image | grep -qx lz4kd
```

`grep -x` 要求**整行完全等于** `lz4kd`。但 Image 里的字符串是嵌在符号名里的：

```
lz4kd_alloc_ctx
lz4kd_compress
lz4kd_decompress
...
```

没有一行是单独的 `lz4kd`，所以永远匹配不到。

**解法**：按可靠性排序，用前两个：

```sh
# ① 符号表（最可靠，能看到真实函数）
nm out/vmlinux | grep -q ' lz4kd_'

# ② Image 里找子串（-a 把二进制当文本处理）
grep -aq lz4kd out/arch/arm64/boot/Image

# ③ .config（只能说明"配置要了"，不能说明"链进去了"）
grep -q CONFIG_CRYPTO_LZ4KD=y out/.config
```

Re-Kernel 同理：

```sh
nm out/vmlinux | grep -q ' rekernel'
grep -aq "Re:Kernel" out/arch/arm64/boot/Image
```

**顺带一个知识点**：`Image` 是 `objcopy` 出来的裸二进制，
`strings` 的默认最小长度是 4，而且会被压缩段干扰。
对内核镜像做字符串检查，`grep -a` 比 `strings | grep` 稳。

### 9.13 坑：把自编内核命名成 `boot_backup_stock`，救砖时刷了自己编的

**现象**：目录里有一个 `boot_backup_stock_20261203.img`，名字写着"原厂备份"，
大小也对（100,663,296 B）。真出事的时候刷它，结果**还是开不了机**——
因为它根本不是原厂。

**怎么发现的**：比对 SHA256。

```text
6A9FDB65...8ACC3A  boot_backup_stock_20261203.img
6A9FDB65...8ACC3A  out/boot-20261201-1400.img   ← 一模一样
B8360295...493BD4  D:\OOS\17.0.0.102\images\boot.img    ← 这才是原厂
B8360295...493BD4  stock_boot.img
```

**根因**：备份脚本 `dd` 出来的是**当前正在跑的内核**，而当时设备上跑的
就是自编的 `1400` 版。文件本身没错，错的是**名字**——`stock` 这个词
让人以为可以拿来救砖。

**判据：看内核 banner 里的主机名**（这段 ASCII 直接躺在 boot.img 里）。

```text
原厂 : Linux version 6.6.118-android15-8-gc4127a25dcf-ab15863337-4k (kleaf@build-host)
自编 : Linux version 6.6.118-android15-8-o-4k                          (builder@builder)
```

两条差异都很硬：原厂串里有 git 描述 `gc4127a25dcf` 和 build id `ab15863337`，
版本串结尾是 `-gc...-4k`；自编的是干净的 `-o-4k`。主机名一个 `kleaf@build-host`，
一个 `builder@builder`。

**解法**：

1. 备份文件按内容命名，不按愿望命名：`boot_backup_<内核串>-<时间>.img`
2. 救砖前先读 banner，看到 `builder@builder` 就拒绝使用这个文件：

   ```text
   [XX]   这个文件是自编内核，不是原厂 boot！
   ```

3. 原厂 boot 的**唯一可信来源**是固件包：`D:\OOS\17.0.0.102\images\boot.img`

**教训**：`dd` 只能备份"现在是什么"，不能备份"原来是什么"。
第一次刷机之前那一份才是原厂，之后所有"备份"都是自编的。

### 9.14 坑：`command not found` 不是内核编译错误

**现象**：某条命令报 `xxx: command not found`，但配置和补丁看起来都没问题。

**根因**：当前 shell 没有加载对应的函数、工具或 `PATH`，不是内核源码错误。

**解法**：手工流程只执行 [BUILD.md](BUILD.md) 里明确写出的命令。看到
`command not found` 时先检查当前目录、`PATH` 和命令是否拼错，不要把它当成
Kbuild 或 Kconfig 问题去改内核源码。

### 9.15 坑：`getprop ro.boot.verifiedbootstate` 显示 `green`，以为没解锁

**现象**：设备明明早就解锁了，刷内核也一直成功，但：

```bash
adb shell getprop ro.boot.verifiedbootstate   # → green
adb shell getprop ro.boot.flash.locked        # → 1
```

看起来像"没解锁 + 已上锁"，按教程应该停下。

**根因**：SUSFS 的 `SPOOF_CMDLINE_OR_BOOTCONFIG` 把 `/proc/cmdline` 里的
`oplusboot.verifiedbootstate=orange` 改成了 `green`。`getprop` 读的就是
cmdline 派生的属性，所以跟着一起变。

证据在 dmesg：

```
susfs:[0][1910][susfs_set_cmdline_or_bootconfig] fake_cmdline_or_bootconfig is set
susfs:[0][1910][susfs_set_cmdline_or_bootconfig] CMD_SUSFS_SET_CMDLINE_OR_BOOTCONFIG -> ret: 0
```

**怎么确认真实状态**：

| 判据 | 真解锁 | 未解锁 |
| --- | --- | --- |
| `fastboot flash boot` 是否 `OKAY` | OKAY | `FAILED (remote: 'Flashing is not allowed')` |
| `fastboot getvar unlocked` | `unlocked: yes` | `unlocked: no` |
| 开机第一屏是否有橙色警告 | 有（一加会显示） | 无 |

最直接的一条：**能刷进去就是解锁了**。SUSFS 只是骗 App，骗不了 bootloader。

**注意**：`fastboot getvar unlocked` 要在 bootloader 里跑，adb 模式下拿不到。

**别做的事**：看到 `green` 就以为没解锁，然后跑去 `fastboot flashing unlock`
——那会**清空全部数据**，而且本来就不需要。

### 9.16 坑：用"命令有没有报错"判断 BBG 是否生效

**现象**：验证 BBG（基带保护）时跑：

```sh
dd if=/dev/zero of=/dev/block/by-name/modem_a bs=512 count=1 2>&1 | grep 'Permission denied'
```

没有输出，于是判断"BBG 没生效，modem 分区被写了"。

**实际是被拦住了**。`dd` 的报错是：

```
dd: /dev/block/by-name/modem_a: write error: Operation not permitted
```

是 `Operation not permitted`（EPERM，内核 LSM 拦的），
不是 `Permission denied`（EACCES，文件权限拦的）。
`grep` 匹配错了字符串，于是"没输出 = 没拦住"，结论正好反了。

**更糟的是**：`dd` 的进度信息写在 stderr，管道一接 `grep` 就容易丢，
你甚至看不到 `0 bytes copied`。

**正确做法：比哈希，不比报错。**

```sh
# 1. 写之前
dd if=/dev/block/by-name/modem_a bs=1M count=1 2>/dev/null | sha256sum
# → bda72ba375324f98435a112b19df924f73f75914a1885d1f8d33207f0e082092

# 2. 尝试写
dd if=/dev/zero of=/dev/block/by-name/modem_a bs=512 count=1 conv=fsync
# → dd: ...: write error: Operation not permitted

# 3. 写之后
dd if=/dev/block/by-name/modem_a bs=1M count=1 2>/dev/null | sha256sum
# → bda72ba375324f98435a112b19df924f73f75914a1885d1f8d33207f0e082092  ← 完全一样
```

**哈希不变 = 一个字节都没写进去 = 拦截成功。**

这是唯一可靠的判据。命令报什么错、返回什么码，都可能骗你。

**顺带**：BBG 连 root 域（`u:r:ksu:s0`）都拦。这是设计如此——
它的目标是"就算你有 root，也别想格式化基带"。所以别用 root 身份测试
然后得出"BBG 没用"的结论，那恰恰证明了它在工作。

**2026-12-03 实测数据**：

```
写前 SHA256: bda72ba375324f98435a112b19df924f73f75914a1885d1f8d33207f0e082092
dd 输出    : write error: Operation not permitted
写后 SHA256: bda72ba375324f98435a112b19df924f73f75914a1885d1f8d33207f0e082092
基带版本   : Q_V1_P14,Q_V1_P14（正常）
分区大小   : 367001600 B（未变）
```

### 9.17 坑：`su -c 'dd ... of=/sdcard/xxx.img'` 报 `No such file or directory`

**现象**：

```bash
adb shell "su -c 'dd if=/dev/block/by-name/boot_a of=/sdcard/_bak.img bs=1M'"
# dd: /sdcard/_bak.img: No such file or directory
# 0 bytes copied
```

**根因**：`su` 出来的 shell 在 `u:r:ksu:s0` 域。SUSFS 的 `SUS_MOUNT` /
`SUS_PATH` 把 `/sdcard` 这条链做了重定向：

```
/sdcard -> /storage/self/primary
```

在普通 shell 里这条链是通的（Android 的 `sdcardfs`/FUSE 挂载），
但在 ksu 域里 `/storage/self/primary` 不可见，于是 `dd` 找不到目标。

注意报错是 `No such file or directory`（ENOENT），**不是** `Permission denied`。
这个区别很重要：看到 ENOENT 要想到"路径不存在"，而不是"权限不够"。

**解法**：改用 `/data/local/tmp`，它在所有域都可写：

```bash
adb shell "su -c 'dd if=/dev/block/by-name/boot_a of=/data/local/tmp/_bak.img bs=1M'"
adb pull /data/local/tmp/_bak.img
adb shell "rm -f /data/local/tmp/_bak.img"
```

**验证**：

```bash
adb shell "su -c 'dd if=/dev/block/by-name/boot_a of=/data/local/tmp/_t.img bs=1M'"
# 96+0 records in
# 96+0 records out
# 100663296 bytes (96 M) copied
```

**手工做法**：备份和校验都写到 `/data/local/tmp`，并且看输出里有没有
`bytes copied`，不要只看退出码——`dd` 失败时退出码可能被 `su` 吞掉。

**顺带**：这个问题是间歇性的。SUSFS 的 mount 隐藏有时序，
刚开机时可能还通，跑一会儿就断了。所以**不要用"上次能跑"来推断"这次也行"**。

---

### 9.18 坑：换固件后门禁 PASS 是假的（缓存没跟固件走）

**现象**：固件从 17.0.0.102 换到 17.0.1.202，门禁照样 1080/1080 PASS，
但新固件实际有 1082 个模块，且 `oplus_bsp_zram_opt.ko` 需要新 hook。

**根因**：模块目录里已有上一版固件的 `.ko`，解包步骤看到文件存在就跳过，
于是门禁比的还是旧模块。

**解法**：每次换固件都把模块解包到**新的空目录**，或按固件目录名隔离
（例如 `vendor-modules-17.0.1.202/`）。不要在旧目录上增量复用。

**教训**：换固件后先看门禁里的模块总数，和 `images/` 里的模块数对不上就是缓存旧了。

---

### 9.19 坑：新固件的 vendor hook 要"声明 + 调用 + 导出"三件套

**现象**：17.0.1.202 的 `oplus_bsp_zram_opt.ko` 引用
`__tracepoint_android_vh_mm_get_zone_mark`，门禁报符号缺失。

**根因**：这个 hook 在 OnePlusOSS 16.0.9.401 基线、AOSP common、
Numbersf Action-Build 里都没有，是 17.0.1.202 新加的。

**解法**（三处缺一不可）：

1. `include/trace/hooks/vmscan.h` 声明：

   ```c
   DECLARE_HOOK(android_vh_mm_get_zone_mark,
   	TP_PROTO(struct zone *zone, unsigned long *mark),
   	TP_ARGS(zone, mark));
   ```

2. `mm/vmscan.c` 的 `pgdat_balanced()` 里调用：

   ```c
   trace_android_vh_mm_get_zone_mark(zone, &mark);
   ```

3. `drivers/android/vendor_hooks.c` 导出：

   ```c
   EXPORT_TRACEPOINT_SYMBOL_GPL(android_vh_mm_get_zone_mark);
   ```

**只做 1+2 不够**：tracepoint 会进 `vmlinux`，但不会进 `vmlinux.symvers`，
门禁仍然 FAIL。验证方法：

```bash
grep mm_get_zone_mark common/out/vmlinux.symvers   # 必须有 3 行
```

补丁：`patches/0002-mm-vmscan-add-android_vh_mm_get_zone_mark-hook.patch`，
按 [BUILD.md](BUILD.md) 的公共补丁顺序手工应用。

### 9.20 坑：以为切管理器要清源码树、重新等 30 分钟

**现象**：看到三个管理器就想每次都删源码树 + `repo sync`，以为切换要重来一遍。

**实际**：

- 为每个管理器准备独立源码树后，切换目录不会碰别的树，也不需要重新同步。
  BakaSU 的 `drivers/kernelsu` 是 BakaSU 驱动，FinaSU 的是 FinaSU 驱动，
  混在一棵树里才会出问题。
- `repo sync` 只在某个源码树还不存在时发生，20~60 分钟；之后切换目录不会再同步。
- 改配置、换补丁或清掉 `out/` 后是全量编译，机械盘上约 9~10 分钟；
  这不是 30 分钟，也不是“卡住了”。
- 只有源码树被改坏，或者混进了别的管理器驱动时，才需要重建那一个源码树。
