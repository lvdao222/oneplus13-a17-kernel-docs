# OnePlus 13（CPH2653 / sun / SM8750）Android 17 自定义内核

一份**在真机上跑通、六个功能全部实测可用**的 OnePlus 13 内核构建记录。

这里没有"理论上应该可以"。下面每一个结论都对应一条可以复现的命令输出。

| 项 | 值 |
| --- | --- |
| 设备 | OnePlus 13，`CPH2653`，代号 `sun`，SoC `SM8750` |
| 固件 | `CPH2653_17.0.0.102(EX01)`，Android 17，补丁级别 2026-10-01 |
| 内核版本串 | `6.6.118-android15-8-o-4k` |
| KMI 代次 | generation 8（`android15-8`） |
| 源码基线 | `OnePlusOSS/kernel_manifest`，分支 `oneplus/sm8750`，清单 `oneplus_13_b.xml` |
| Root 方案 | BakaSU built-in（`KSU_VERSION = 30700 + 提交数`，当前设备为 35294） |
| 验证状态 | **已刷入真机，正常开机，六个功能逐项触发验证通过** |

> **设备上跑的是本地编译产物**，不是上游 `lvdao222/A_lvdao_gki` 的云编译产物。
> 两者的差别：本内核多了 lz4kd、Re-Kernel，并且 SUSFS 是 v2.4.0。
> **KPN / KPM 没有打进去**（`KPM_MODE=N/A`），工具在 `patches/kpn/` 里但未在真机验证。
> 判定依据（三条一起看，别只看 `uname -r`）：
>
> ```bash
> adb shell "su -c 'cat /proc/version'"
> # → Linux version 6.6.118-android15-8-o-4k (builder@builder) ... #1 SMP PREEMPT Thu Dec 3 01:43:55 HKT 2026
> adb shell "su -c 'grep -c rekernel /proc/kallsyms'"      # → 18
> adb shell "su -c 'cat /sys/block/zram0/comp_algorithm'"  # → ... [lz4kd]
> ```

---

## 目录

| 文档 | 读者 | 内容 |
| --- | --- | --- |
| [docs/BEGINNER.md](docs/BEGINNER.md) | 完全不懂的人 | 用比喻讲清楚内核是什么、为什么难、出事了怎么办 |
| [docs/BUILD.md](docs/BUILD.md) | 想自己编的人 | 从装 WSL 开始的全步骤，照做即可 |
| [docs/PITFALLS.md](docs/PITFALLS.md) | 想搞懂原理的人 | 每个坑的现象、根因、解法、怎么避免 |

**本轮（2026-12-03）新增：**

- [docs/BUILD.md 第 13 章](docs/BUILD.md) — ZRAM 换 lz4kd 的完整流程
- [docs/BUILD.md 第 14 章](docs/BUILD.md) — Re-Kernel 集成（为什么必须 `=y`）
- [docs/BUILD.md 第 15 章](docs/BUILD.md) — KPM / KPN 内核模块实现方式
- [docs/PITFALLS.md 第九部分](docs/PITFALLS.md) — ZRAM / Re-Kernel / 版本串的 8 个新坑
- [docs/BEGINNER.md 第 10 章](docs/BEGINNER.md) — 用初中生能懂的话讲 ZRAM

**脚本：**

| 脚本 | 用途 |
| --- | --- |
| `build/wizard.sh` | 向导式编译：中文提问，回车用默认值，自动生成临时配置 |
| `build/build.sh` | 真正的编译流程（13 步，带进度条） |
| `build/make-zram-module.sh` | 生成「开机切换 zram 算法」的纯脚本模块 |
| `flash/flash.ps1 -Mode Verify` | 刷后自检：内核身份 / 哈希 / lz4kd / Re-Kernel / 六项功能 |

补丁和配置片段都在 [`patches/`](patches/)，可以直接拿去用：

| 内容 | 位置 |
| --- | --- |
| 6 个功能补丁 | `patches/*.patch` |
| SUSFS 新增源文件（v2.4.0） | `patches/susfs4ksu/` |
| 7 个配置片段 | `patches/config/*.cfg` |
| 每个补丁的来源与许可 | [`patches/README.md`](patches/README.md) |

三个关键工具（解厂商模块、ABI 门禁、重打包 boot.img）的完整源码
贴在 BUILD.md 的**附录 A / B / C**，复制出来就能跑，不依赖本仓库其他文件。

### 版本策略（重要）

**管理器 APK 和内核驱动必须来自同一个 commit。** 两边的版本号公式完全相同：

```
版本号 = 30700 + git rev-list --count HEAD
```

所以"最新内核 + 旧管理器"一定会提示版本不匹配。正确做法是找 BakaSU 在 GitHub 上
**最近一次成功的 `build-manager` CI**，用它的 `head_sha` 编内核、用它的
`Manager-release` 产物做 APK。一次 CI = 一对配套的内核和管理器。

`SUSFS` 同理：默认拉上游最新（当前 `v2.4.0`），补丁打不上才往回退，
退回 3 版仍不行才用本仓库的快照。详见 [PITFALLS.md 3.7](docs/PITFALLS.md)。

回退分三个阶段，比"拉最新"多两道保险：

| 阶段 | 触发条件 | 动作 |
| --- | --- | --- |
| 1 | `patch --dry-run` 不通过 | `HEAD~1`，最多 `SUSFS_MAX_ROLLBACK` 次 |
| 2 | 补丁能打但**编不过** | 继续 `HEAD~1` |
| 3 | 上游全退完仍不行 | 用 `patches/` 里的快照 |

阶段 1 的 dry-run 是"一个字节都不写"的预演；真打中途失败会把这次改过的
文件还原（`git checkout` + 删除新建文件 + 清 `.rej`），保证下一轮是干净树。
没有这一步，回退时会不停地在脏树上重打，看起来"每一版都打不上"。

对应开关在 `build/config.sh`：

| 变量 | 默认 | 说明 |
| --- | --- | --- |
| `SUSFS_SOURCE` | `latest` | `latest` 跟上游 / `pinned` 只用快照 |
| `SUSFS_USE_DEV` | `0` | 1 = 用 `-dev` 分支 |
| `SUSFS_COMMIT` | 空 | 填哈希就锁死 |
| `SUSFS_MAX_ROLLBACK` | `3` | 最多往回退几版 |

> 构建 / 刷入的一键脚本不在这个仓库里，随交付目录单独提供。
> 本文档只讲**原理和手工步骤**，照着做完全不需要那些脚本。

---

## 1. 一句话结论

Android 17 的 OnePlus 13 内核，**仍然是 6.6.118 / android15-6.6 / KMI 8**。
OnePlusOSS 没有 `sm8750_b_17.0.0_*` 分支，也不需要。

所以正确做法不是"找 A17 的内核源码"，而是：

1. 用 **Android 16 的源码基线**（`oneplus_13_b.xml`）
2. 用**原厂 Android 17 boot.img 里提取的 config** 作为配置基线
3. 保证版本串**逐字符等于** `6.6.118-android15-8-o-4k`
4. 用 **ABI 门禁**验证 1080 个厂商模块的符号 CRC 全部匹配

这四条只要错一条，刷进去就是卡第一屏。

---

## 2. 六个功能

| 功能 | 配置项 | 实测验证 |
| --- | --- | --- |
| **BBG** 基带保护 | `CONFIG_BBG=y` | 写 `modem_a` → `EPERM`；写 `boot_a` → 放行 |
| **NETFILTER** 网络扩展 | `CONFIG_IP_SET` 全子项 + `IP6_NF_NAT` | `-j TTL` / `-j HL` / IPv6 `MASQUERADE` 全部成功 |
| **CCM** 拥塞控制 | `CONFIG_TCP_CONG_BBR3=y` | `reno bbr bbr3 cubic`，可切到 `bbr3` |
| **UNICODE** 绕过修复 | `CONFIG_UNICODE=y` + 补丁 | `ignore_init()` 已移除，`utf8data` 重新生成 |
| **HMBIRD** 风驰调度 | `CONFIG_HMBIRD_SCHED=y` | `/proc/hmbird_sched/` 32 个节点，可启停 |
| **DROID SPACES** 容器 | `CONFIG_NTSYNC=y` + `SYSVIPC` | `/dev/ntsync` 存在，10 个命名空间齐全 |

另外还有 **SUSFS**（`CONFIG_KSU_SUSFS=y`）和 **BakaSU**（`CONFIG_KSU=y`）。

### 六个功能是"全部打开"的，不是按上游默认

上游 `lvdao222/A_lvdao_gki` 的云编译面板里，默认只勾了前三个
（BBG、NETFILTER、CCM），后三个（UNICODE、HMBIRD、DROID_SPACES）是空着的。
本内核把这六个**全部打开**，并且在真机上逐项验证过：

| 功能 | 上游面板 | 本内核 | 真机证据 |
| --- | --- | --- | --- |
| BBG | 勾选 | 开 | 写 `modem_a` → `EPERM`，写 `boot_a` → 放行 |
| NETFILTER | 勾选 | 开 | `-j TTL` / `-j HL` / IPv6 `MASQUERADE` 均成功 |
| CCM | 勾选 | 开 | `reno bbr bbr3 cubic`，可切 `bbr3` |
| UNICODE | **未勾** | **开** | `ignore_init` 出现次数 0；`utf8data` 重生成 +3346/−3427 |
| HMBIRD | **未勾** | **开** | `/proc/hmbird_sched/` 32 节点；`echo 1` → `hmbird enabled finished` |
| DROID SPACES | **未勾** | **开** | `/dev/ntsync` 存在（misc 258）；10 个命名空间齐全 |

设备上 `/proc/config.gz` 的实际值：

```text
CONFIG_BBG=y                CONFIG_UNICODE=y
CONFIG_IP_SET=y             CONFIG_HMBIRD_SCHED=y
CONFIG_IP6_NF_TARGET_MASQUERADE=y    CONFIG_NTSYNC=y
CONFIG_TCP_CONG_BBR3=y      CONFIG_SYSVIPC=y
CONFIG_TCP_CONG_ADVANCED=y  CONFIG_KSU=y  CONFIG_KSU_SUSFS=y
```

> **含 Re:Kernel**（`CONFIG_REKERNEL=y`）。上游面板默认不带，本内核编进去了。
> 判据：`grep -c rekernel /proc/kallsyms` 返回 **18**，符号是 netlink 系的
> （`rekernel_netlink_start` / `_stop` / `_ready`），**没有 `/proc` 节点**——
> 这是正常的，它走 generic netlink，不要拿"找不到 `/proc/rekernel`"当没编进去。
>
> 注意：`Re:Kernel` 只管墓碑冻结的进程，**不碰网络栈**。FCM 偶尔收不到不是它导致的，
> 而是被冻结的 App 收不到推送——把微信/QQ 加进墓碑白名单即可。

### 关于 HMBIRD 的 `scx_enable=0`

编译进去 ≠ 立刻接管调度。默认 `scx_enable=0` 是 OPLUS 的**按需启用**设计：
游戏 / 重载场景由厂商模块自己打开。这不是 bug，不要手动改成默认 1。

想立刻验证它能不能工作：

```bash
adb shell su -c 'echo 1 > /proc/hmbird_sched/scx_enable'
adb shell su -c 'dmesg | grep hmbird | tail -2'
# 期望：<hmbird_sched>:hmbird enabled finished
adb shell su -c 'echo 0 > /proc/hmbird_sched/scx_enable'   # 恢复默认
```

### 关于 ipset 命令

内核侧 18 个 `CONFIG_IP_SET*` 全开，`iptables -m set` 可以正常匹配集合。
但 **Android 系统镜像本身不带 `ipset` 这个命令行程序**，
所以你敲 `ipset create` 会得到 `inaccessible or not found`。
那是缺用户态工具，不是内核没编。

---

## 3. 可复现性证据

这不是"我编出来能开机"就完事。按 [BUILD.md](docs/BUILD.md) 的步骤从零重编一次，
和已验证的产物逐项对比：

| 产物 | 大小 | 结果 |
| --- | --- | --- |
| `Image` | 37,288,448 B | **字节数完全相同** |
| 二进制差异 | — | **1127 字节 / 33 处连续差异，聚成 5 个区域** |
| `vmlinux.symvers` | 16,447 个符号 | **逐字节相同，CRC 零差异** |

> 上表是 `20261201-1400` 那一版两次独立编译的对比（同源码、同配置、同工具链）。
> 设备上现在跑的是 `20261203-0138`，多了 lz4kd / Re-Kernel，符号数 16,458，
> config 7,860 行——与设备 `/proc/config.gz` 拉下来 **逐行零差异**。

那 1127 字节的差异，全部是构建期的随机/时间信息，逐条确认过：

1. 版本 banner 里的编译序号 `#7` → `#1`
2. 版本 banner 里的时间戳 `Mon Nov 30 22:31:39` → `Tue Dec 1 00:29:54`
3. GNU build-id（链接器随机生成）
4. 自动生成的模块签名密钥序列号
5. `.notes` 段里的构建时间字符串

**结论：源码、配置、编译结果都是确定的，只有 build-id 这类天然随机的部分不同。**
也就是说，任何人按 BUILD.md 走一遍，得到的内核在功能上完全等价。

### 三处独立证据互相印证

| 检查 | 结果 |
| --- | --- |
| `vmlinux.symvers` 对比 | **逐字节相同**，16447 个符号，CRC 零差异（1400 版） |
| `config` 对比 | 1400 版 7848 行；设备现跑 0138 版 **7860 行，与 `/proc/config.gz` 零差异** |
| `Image` 大小 | 37,288,448 B，**完全相同** |
| `Image` 二进制 | 差 1127 字节，仅 build-id / 时间戳 / 签名密钥序列号 |
| `boot_a` 回读 | `85d8d15a…eb21`，与 `boot-20261203-0138.img` **逐字节一致** |

符号表相同 → ABI 相同；配置相同 → 功能相同。
这两条已经足以证明"编出来的东西就是设备上跑的东西"。

### ABI 门禁输出

```text
内核导出符号   : 16458          # 0138 版；1400 版是 16447
模块导出符号   : 46501
待检模块总数   : 1080
vendor_boot_ramdisk : 520/520 clean
vendor_dlkm         : 464/464 clean
system_dlkm         :  96/96  clean
module_layout 分布  : {'0x4e276f37': 1080}
门禁结果: PASS ✔ 可以刷
```

`module_layout` 的 CRC 是 ABI 的"指纹"。它必须等于 `0x4e276f37`。
第一次失败的构建是 `0xedf6731b`——差这一个数字，1080 个模块全部拒绝加载，直接卡第一屏。

---

## 4. 源码锁定

| 仓库 | 分支 / 清单 | commit |
| --- | --- | --- |
| `OnePlusOSS/kernel_manifest` | `oneplus/sm8750` + `oneplus_13_b.xml` | `f8e50677874c65b6da41057d2f39be7b4ef3c08a` |
| `common` | `oneplus/sm8750_b_16.0.0_oneplus_13` | `e1b346b6b4f4096eb342ae3684838a942fd6f6c4` |
| `msm-kernel` | 同上 | `6028f47faddaa27700f8dd3a1d83906ea8f27170` |
| `modules` / `devicetree` | 同上 | `d50b305f7da9e14715a25120a4ac7b1a4b8b97c3` |
| `BakaSU` | `Baka-SU/BakaSU` `main` | `8f80c067`（35294，设备现跑） |
| clang | `prebuilts/clang/host/linux-x86/clang-r510928` | — |

> BakaSU 的仓库地址是 `Baka-SU/BakaSU`，分支 `main`。
> 网上流传的 `Numbersf/BakaSU` + 分支 `BakaSU` 已经 404。

---

## 5. 配置片段

`patches/config/` 下 7 个文件，按顺序合并进 `gki_defconfig` 即可：

| 文件 | 内容 |
| --- | --- |
| `00-base.cfg` | BakaSU + SUSFS + `TRIM_UNUSED_KSYMS=n` + Unicode 依赖 |
| `10-bbg.cfg` | BBG，且 `BBG_BLOCK_BOOT` / `BBG_BLOCK_RECOVERY` 关闭 |
| `20-netfilter.cfg` | ipset 全子项、IPv6 NAT、TTL/HL、ECN |
| `30-ccm.cfg` | BBRv3（必须在 `TCP_CONG_ADVANCED` 之内） |
| `40-unicode.cfg` | Unicode 表 |
| `50-hmbird.cfg` | HMBIRD，且关掉互斥的 `SCHED_CLASS_EXT` / `SLIM_SCHED` |
| `60-droidspaces.cfg` | ntsync、SysV IPC、命名空间、tmpfs xattr |

合并结果已验证：**7860 行，与设备实际生效的 `/proc/config.gz` 逐行零差异。**
（`20261201-1400` 那版是 7848 行，0138 加了 lz4kd / Re-Kernel 后变成 7860。）

---

## 6. 三个最容易踩的坑

完整清单见 [PITFALLS.md](docs/PITFALLS.md)，这里只列最贵的三个。

### 6.1 用 Bazel 编 `//common:kernel_aarch64`

那是**纯 GKI 配置**，不含 OnePlus 的任何 vendor 配置。
编出来的 `module_layout` 是 `0xedf6731b`，和设备的 `0x4e276f37` 对不上。

**正确做法**：从原厂 `boot.img` 里提取 config 当基线。

### 6.2 用系统 clang 跑 `savedefconfig`

系统的 clang 版本不对，所有 `cc-option` 探测全部失败，
于是 `CFI_CLANG`、`SHADOW_CALL_STACK`、`KASAN_HW_TAGS`、
`UNWIND_TABLES`、`DYNAMIC_SCS` 这些会被**静默删掉**——
不报错，不警告，编出来的内核直接不能用。

**正确做法**：用源码树里的 `prebuilts/clang/host/linux-x86/clang-r510928`。

### 6.3 版本串多一个字符

`CONFIG_LOCALVERSION` 不管怎么设，最后都会变成
`6.6.118-android15-8-o-4k-g1b346b6b4f4-dirty` 或带 `+`。
多一个字符，`vermagic` 就不匹配，模块全部拒绝加载。

**正确做法**：改 `scripts/setlocalversion` 的最后一行，
直接 `echo "6.6.118-android15-8-o-4k"`。

---

## 7. 验证过的正常告警

刷完看 `dmesg`，这几条**一定会出现**，都是正常的，别去"修"：

| 告警 | 原因 |
| --- | --- |
| `WARNING at mm/page_alloc.c:3101` | 厂商 `camera.ko` 用 `__GFP_NOFAIL` 申请 order>1 |
| `Unbalanced IRQ 425 wake disable` | `qca_cld3` WiFi 驱动的既有行为 |
| `cpudmof/0..7` 常驻 D 状态 + `hung_task` | 高通 DMOF 设计如此，**不要关** `DETECT_HUNG_TASK` |

---

## 8. 环境（本次验证用的机器）

| 项 | 值 |
| --- | --- |
| 宿主 | Windows 10 19045 |
| 虚拟化 | WSL2 |
| 发行版 | Ubuntu 24.04.5 LTS |
| CPU / 内存 | 12 核 / 15 GB |
| 磁盘 | 500 GB **机械盘**（WDC WD5000AZLX） |
| 并发 | `-j6` + rename 竞态自动重试 |
| 首次完整编译 | 约 40 分钟（3000+ 个 `.o` 全编） |
| 增量编译 | **实测 7 分 58 秒**（2026-12-03，改 SUSFS / 改配置） |

机械盘上并发超过 6 会随机出现 `unable to rename temporary`，
这是文件系统竞态，不是代码问题。SSD 可以拉到 12。

> 40 分钟和 8 分钟的区别在于 `make` 要不要重编全部文件。换补丁、改 config、
> 改 banner 都是增量；`--clean` 或 `repo sync` 之后回到 40 分钟。

---

## 9. 免责声明

- 本文档只针对 **OnePlus 13 `CPH2653` / `sun` / `SM8750` / `CPH2653_17.0.0.102`**。
  其他机型、其他固件版本**没有验证过**，照搬后果自负。
- 刷内核需要解锁 bootloader，会失去保修、影响部分银行/支付类 App。
- 刷机有风险。**先备份自己的 boot 分区**，并确认能进 fastboot。
- 固件大版本升级后必须重新提取 config 并重编，不能直接用旧内核。
- 本项目与 OnePlus、OPPO、KernelSU、BakaSU 官方均无关联。

---

## 10. 许可

本仓库的**文档与配置片段**以 [GPL-3.0](LICENSE) 发布。

内核源码本身来自 OnePlusOSS，遵循其原有许可（GPL-2.0）。
本文档中引用的第三方项目：

| 项目 | 许可 |
| --- | --- |
| Linux kernel | GPL-2.0 |
| KernelSU / BakaSU | GPL-2.0 |
| SUSFS (susfs4ksu) | GPL-2.0 |
| Baseband-guard | GPL-2.0 |
| AnyKernel3 | 见其自带 LICENSE |

文档里出现的所有设备标识（序列号、IMEI 等）均已移除。

---

## 11. 致谢

- [OnePlusOSS](https://github.com/OnePlusOSS) —— 公开内核源码
- [Baka-SU](https://github.com/Baka-SU/BakaSU) —— 管理器内核
- [simonpunk/susfs4ksu](https://github.com/simonpunk/susfs4ksu) —— SUSFS
- [vc-teahouse/Baseband-guard](https://github.com/vc-teahouse/Baseband-guard) —— BBG
- [osm0sis/AnyKernel3](https://github.com/osm0sis/AnyKernel3) —— 刷机脚本框架
