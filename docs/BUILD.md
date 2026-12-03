# 编译文档 —— OnePlus 13（CPH2653 / sun / SM8750）Android 17 自定义内核

本文只讲**怎么把内核编出来**。从装系统开始，一步一步，照做即可。
踩坑过程、为什么这么做，看 [PITFALLS.md](PITFALLS.md)。完全不懂 Linux 的话先看 [BEGINNER.md](BEGINNER.md)。

---

## 0. 先确认你要编的是什么

| 项 | 值 |
| --- | --- |
| 设备 | OnePlus 13，型号 `CPH2653`，内部代号 `sun`，SoC `SM8750` |
| 目标固件 | `CPH2653_17.0.0.102(EX01)`，Android 17 |
| 内核版本串 | `6.6.118-android15-8-o-4k` |
| KMI 代次 | generation 8（`android15-8`） |
| 源码基线 | `OnePlusOSS/kernel_manifest` 分支 `oneplus/sm8750`，清单 `oneplus_13_b.xml` |

> **最容易搞错的一点**：OnePlusOSS 没有 `sm8750_b_17.0.0_*` 分支。
> Android 17 的原厂内核仍然是 6.6.118 / android15-6.6 / KMI 8，
> 所以源码基线还是 `16.0.0` 那条。**不要**去找 17.0.0 的源码分支，
> 也不要用 `oneplus_13.xml`（那是 Android 15 的）。

---

## 1. 装 Linux 环境

内核必须在 Linux 上编。Windows 用户用 WSL2，这是最省事的路线。

### 1.1 安装 WSL2 + Ubuntu 24.04

以**管理员身份**打开 PowerShell：

```powershell
wsl --install -d Ubuntu-24.04
```

装完重启电脑，第一次启动会让你设一个 Linux 用户名和密码（随便设，记住就行）。

验证：

```powershell
wsl -l -v
```

应该看到 `Ubuntu-24.04` 且 `VERSION` 是 `2`。

### 1.2 给 WSL 多分点资源（重要）

默认 WSL 只给一半内存，编译内核会 OOM。在 Windows 用户目录下建
`C:\Users\<你的用户名>\.wslconfig`：

```ini
[wsl2]
memory=12GB
processors=8
swap=8GB
```

数字按你的机器改。规则：内存给物理内存的 60%~75%，进程数给物理核心数的一半到全部。

改完执行 `wsl --shutdown`，再重新打开 WSL 生效。

### 1.3 装编译依赖

进入 WSL（PowerShell 里敲 `wsl`），然后：

```bash
sudo apt update
sudo apt install -y \
  git python3 make patch gcc bc bison flex \
  zip unzip cpio rsync curl wget \
  libssl-dev libelf-dev libncurses-dev \
  lz4 e2fsprogs erofs-utils device-tree-compiler
```

每个包的作用（知道在装什么，出问题好排查）：

| 包 | 用途 |
| --- | --- |
| `git` `python3` | `repo` 工具和各类脚本依赖 |
| `make` `gcc` `bc` `bison` `flex` | 内核 Kbuild 自身要用 |
| `libssl-dev` `libelf-dev` | 模块签名、ELF 解析 |
| `lz4` | 解 `vendor_boot.img` 里的 ramdisk |
| `e2fsprogs` | 提供 `debugfs`，解 ext4 的 `vendor_dlkm.img` |
| `erofs-utils` | 提供 `fsck.erofs`，解 erofs 的 `system_dlkm.img` |
| `device-tree-compiler` | 处理 dtb（一般用不到，装上保险） |

### 1.4 装 `repo`

`repo` 是 Google 的多仓库管理工具，Android 内核源码用它拉。

```bash
mkdir -p ~/bin
curl -s https://storage.googleapis.com/git-repo-downloads/repo > ~/bin/repo
chmod a+x ~/bin/repo
echo 'export PATH=$HOME/bin:$PATH' >> ~/.bashrc
source ~/.bashrc
repo --version
```

### 1.5 确认磁盘空间

源码 + 编译产物大约要 **60~80 GB**。检查：

```bash
df -h ~
```

`Avail` 小于 100G 就先清理。如果 WSL 装在 C 盘且空间不够，可以把源码放到
`/mnt/d/` 下（会慢一些，但能用）。

---

## 2. 拉源码

### 2.1 建立工作目录

```bash
mkdir -p /work/oneplus13 && cd /work/oneplus13
```

后面所有命令都在 `/work/oneplus13` 下执行。想换路径就全文替换成你的。

### 2.2 初始化 manifest

```bash
repo init -u https://github.com/OnePlusOSS/kernel_manifest.git \
  -b oneplus/sm8750 \
  -m oneplus_13_b.xml \
  --no-clone-bundle --no-tags
```

三个参数的含义：

- `-u`：清单仓库地址
- `-b`：分支（`oneplus/sm8750`）
- `-m`：用哪个 XML 清单。**OnePlus 13 必须是 `oneplus_13_b.xml`**

> 为什么是 `_b`：`oneplus_13.xml` 对应 Android 15 基线，
> `oneplus_13_b.xml` 才是 16/17 这条线。选错的直接后果是内核 ABI 不匹配，
> 刷上去卡第一屏。

### 2.3 同步

```bash
repo sync -c -j8 --no-clone-bundle --no-tags --force-sync
```

耗时取决于网速，**20~60 分钟**很正常。中途断了直接重跑同一条命令，`repo` 会接着下。

`-j8` 是并发数，网络差就降到 `-j4`。

### 2.4 验证拉对了

```bash
cd kernel_platform/common
git log --oneline -1
```

应该看到类似：

```
e1b346b6b Synchronize code for OnePlus CPH2649_16.0.9.401(EX01) CPH2653_16.0.9.401(EX01) ... Based on QCOM release TAG:android15-6.6-2026-01_r22
```

再看内核版本号：

```bash
head -6 Makefile
```

应该是：

```
VERSION = 6
PATCHLEVEL = 6
SUBLEVEL = 118
```

**如果不是 6.6.118，说明源码基线不对，先别往下走。**

### 2.5 记录锁定的 commit（可选但强烈建议）

```bash
cd /work/oneplus13
git -C kernel_platform/common rev-parse HEAD
git -C .repo/manifests rev-parse HEAD
```

把这两个 40 位哈希记下来。以后想复现同一份内核，用这两个值锁死。

---

## 3. 安装 BakaSU（管理器内核）

BakaSU 是 KernelSU 的一个分支，提供 root 和模块管理。它不在 OnePlus 的源码里，
要单独拿。

### 3.1 拿源码

```bash
cd /work/oneplus13
# blobless clone：拿到完整提交历史，但不下文件内容，约 30 秒
git clone --filter=blob:none https://github.com/Baka-SU/BakaSU.git /work/bakasu-mirror
```

> 仓库地址是 `Baka-SU/BakaSU`，分支 `main`。
> 网上有些教程写 `Numbersf/BakaSU` + 分支 `BakaSU`，那是**旧地址，现在 404**。

**为什么要完整历史，而不是 `--depth=1`：**

`KSU_VERSION = 30700 + 提交数`。用 `--depth=1` 克隆，提交数永远是 1，
算出来是 30701 —— 和管理器差了三万多个版本号，管理器会直接报版本不匹配。

必须能 `git rev-list --count HEAD` 数到全部 4592 个提交。`--filter=blob:none`
只跳过文件内容，提交历史是完整的，体积还小。

### 3.1b 选哪一次提交：跟最新成功的 CI 走

管理器 APK 和内核驱动**必须来自同一个 commit**。做法：

```bash
# 看 main 上最近成功的 build-manager CI
gh api "repos/Baka-SU/BakaSU/actions/workflows/build-manager.yml/runs?branch=main&status=success&event=push&per_page=5" \
  --jq '.workflow_runs[] | [.id, .head_sha, .created_at] | @tsv'
```

输出第一行就是最新一次。它的 `head_sha` 就是你要 checkout 的 commit，
它的 `id` 就是要去下载 APK 的 run。两边同源，版本号必然一致。

```bash
cd /work/bakasu-mirror
git checkout 6a9851e06ef5173af3f9b4c22231817bec5bb828
git rev-list --count HEAD      # → 4592
git describe --tags --always --abbrev=0   # → v4.2.0-rc3
```

如果这次 CI 的代码编译内核失败，就往回退一个 run（`933b5cba`、`fad39fbe`…），
重新算版本号。`build/build.sh` 会自动做这件事，最多退 5 次。

### 3.2 复制进内核树

```bash
KSU=/work/oneplus13/kernel_platform/common/drivers/kernelsu
mkdir -p "$KSU"
# 用 archive 导出，比 cp -a 干净（不会带 .git，也不会带工作区改动）
git -C /work/bakasu-mirror archive 6a9851e06ef5173af3f9b4c22231817bec5bb828 kernel uapi \
  | tar -x -C /tmp/bakasu-export
cp -a /tmp/bakasu-export/kernel/. "$KSU/"
cp -a /tmp/bakasu-export/uapi "$KSU/uapi"
```

### 3.3 删掉 `.git`

```bash
rm -rf "$KSU/.git"
```

**这一步不能省**。上游 `Kbuild` 会用 `git rev-list --count HEAD` 算版本号，
把 `.git` 一起复制进来会让它算出一个错误的版本，管理器会提示"内核版本不匹配"。

### 3.4 修 `include/uapi` 断链

```bash
ls -l "$KSU/include/uapi"
```

上游这个软链指向 `../../uapi`，复制进来后指向的位置是错的。改成：

```bash
rm -f "$KSU/include/uapi"
ln -s ../uapi "$KSU/include/uapi"
```

不修的话编译会报：

```
fatal error: 'uapi/app_profile.h' file not found
fatal error: 'uapi/supercall.h' file not found
```

### 3.5 把 `Kbuild` 改成不依赖 git

打开 `$KSU/Kbuild`，找到这几行（行号可能略有不同）：

```make
KSU_SRC := $(realpath $(dir $(abspath $(lastword $(MAKEFILE_LIST)))))
LOCAL_GIT_EXISTS := $(shell test -e $(KSU_SRC)/../.git && echo 1 || echo 0)
$(error You should use $(REPO_NAME) as a git submodule instead of copying code directly)
$(shell cd $(KSU_SRC); [ -f ../.git/shallow ] && $(GIT_BIN) fetch --unshallow)
KSU_LOCAL_VERSION := $(shell cd $(KSU_SRC); $(GIT_BIN) rev-list --count HEAD)
KSU_VERSION := $(shell expr 30000 + $(KSU_LOCAL_VERSION) + 700)
KSU_TAG_NAME := $(shell cd $(KSU_SRC); $(GIT_BIN) describe --abbrev=0 --tags ...)
KSU_COMMIT_SHA := $(shell cd $(KSU_SRC); $(GIT_BIN) rev-parse --short=8 HEAD ...)
```

全部换成固定值：

```make
KSU_SRC := $(srctree)/$(src)

LOCAL_GIT_EXISTS := 1
KSU_LOCAL_VERSION := 4594          # 随 CI 变，这里只是举例
KSU_VERSION := 35294
KSU_TAG_NAME := v4.2.0-rc3
KSU_COMMIT_SHA := 8f80c067
KSU_BRANCH_NAME := main
```

同时删掉这两段（否则会 `$(error)` 或读到错误值）：

```make
# 删掉：必须是 git submodule 的检查
ifeq ($(LOCAL_GIT_EXISTS),0)
$(info -- Can't find $(REPO_NAME) git submodule!)
$(error You should use $(REPO_NAME) as a git submodule instead of copying code directly)
endif

# 删掉：工作区有改动就改 SHA 的那段
ifneq ($(shell cd $(KSU_SRC); $(GIT_BIN) diff-index --quiet HEAD; echo $$?),0)
KSU_COMMIT_SHA := ...
endif
```

**`KSU_VERSION` 的算法是 `30700 + 提交数`，不是随便填的常数。**
`35294` = `30700 + 4594`，对应 `v4.2.0-rc3` 的 `8f80c067`（设备现跑的这版）。

> 历史值：`35292` = `30700 + 4592`，对应 `6a9851e0`。这个数每天都在变，
> **不要抄本文档里的数字**，用 `git rev-list --count HEAD` 自己算。

这个数字**必须**和你要装的管理器 APK 的 `versionCode` 完全一致，否则管理器首页会提示
`require_kernel_version` / `require_manager_version`。

> 正确做法不是手抄常数，而是让脚本从 commit 算出来（见 3.8）。
> 手抄数字在你换 commit 的那一刻就过期了。

### 3.6 挂进 Kbuild

`kernel_platform/common/drivers/Makefile` 末尾加一行：

```make
obj-$(CONFIG_KSU) += kernelsu/
```

`kernel_platform/common/drivers/Kconfig` 的 `endmenu` **之前**加一行：

```kconfig
source "drivers/kernelsu/Kconfig"
```

> 顺序很重要：`source` 必须写在 `endmenu` 之前，否则 Kconfig 语法错误。

---

## 4. 打功能补丁

以下命令都在 `kernel_platform/common` 目录下执行。

```bash
cd /work/oneplus13/kernel_platform/common
# 本仓库的 patches 目录（换成你 clone 下来的实际路径）
PATCHES=/work/oneplus13-baka/release/patches
```

### 4.1 SUSFS（隐藏 root 痕迹）

> **版本要求（2026-12-03 实测）**：BakaSU 从 35291 起要求
> **SUSFS >= v2.4.0**，因为 `dispatch.c` 直接用
> `CMD_SUSFS_SET_SUS_PATH_UID_FILTER`（`0x55554`），这个常量是 2.4.0 才加的。
>
> 用 2.3.0 的 `susfs_def.h` 编译会直接失败：
>
> ```
> error: use of undeclared identifier 'CMD_SUSFS_SET_SUS_PATH_UID_FILTER'
> ```
>
> 先确认版本：
>
> ```bash
> grep -m1 SUSFS_VERSION include/linux/susfs.h
> # 期望：#define SUSFS_VERSION "v2.4.0"
> grep CMD_SUSFS_SET_SUS_PATH_UID_FILTER include/linux/susfs_def.h
> # 期望：#define CMD_SUSFS_SET_SUS_PATH_UID_FILTER 0x55554
> ```
>
> **如果树里是旧版**：只覆盖三个私有文件即可，**不要重打整份补丁**
> （否则 `fs/namei.c` 会出现重复的 `found_sus_path`，见 PITFALLS 9.10）：
>
> ```bash
> SNAP=/mnt/d/oneplus13-baka/release/patches/susfs4ksu
> cp -f $SNAP/include/linux/susfs.h     include/linux/susfs.h
> cp -f $SNAP/include/linux/susfs_def.h include/linux/susfs_def.h
> cp -f $SNAP/fs/susfs.c                fs/susfs.c
> ```

```bash
cd /work && git clone --depth=20 -b gki-android15-6.6 \
  https://gitlab.com/simonpunk/susfs4ksu.git

cd /work/oneplus13/kernel_platform/common
S=/work/susfs4ksu/kernel_patches
patch -p1 -F 3 --forward < $S/50_add_susfs_in_gki-android15-6.6.patch
cp -a $S/fs/. fs/
cp -a $S/include/linux/. include/linux/
```

`susfs4ksu` 的 `fs/susfs.c` 和 `include/linux/susfs*.h` 是**新增文件**，不在 patch 里，
必须单独复制。

上游：`simonpunk/susfs4ksu`，分支 `gki-android15-6.6`。

**默认拉最新，打不上才回退。** 上游 `lvdao222/A_lvdao_gki` 的云编译工作流就是这个
语义（`SUSFS_META`），本地脚本照搬了同一套逻辑：

1. clone 上游最新，先 `patch --dry-run`（一个字节都不写）
2. dry-run 过了才真打；真打中途失败会**把这次改过的文件还原**，不留半成品
3. 打不上就 `git checkout HEAD~1` 再试，最多退 `SUSFS_MAX_ROLLBACK`（默认 3）次
4. 编译阶段如果发现"补丁能打但编不过"，还会继续往回退
5. 全都打不上，才用 `release/patches/` 里快照的那一版；快照也打不上就硬失败

对应 `build/config.sh` 的开关：

| 变量 | 默认 | 说明 |
| --- | --- | --- |
| `SUSFS_SOURCE` | `latest` | `latest` 跟上游 / `pinned` 只用快照 |
| `SUSFS_USE_DEV` | `0` | 1 = 改用 `-dev` 分支 |
| `SUSFS_COMMIT` | 空 | 填 40 位哈希就锁死，不再跟最新 |
| `SUSFS_MAX_ROLLBACK` | `3` | 最多往回退几版 |
| `SUSFS_CLONE_DEPTH` | `0` | 0 = 自动（回退次数 + 6） |

想复现某一次编译，把 commit 钉死：

```bash
SUSFS_COMMIT="27dd26e169d1ccec7b4d48bb2d157aaa90bb18a5"   # v2.4.0
```

当前快照是 **v2.4.0**（`27dd26e1`，2026-11-28），补丁 3422 行。
相比 v2.3.0 的主要变化：

- 新增 `sus_path` 的 UID 过滤（`CMD_SUSFS_SET_SUS_PATH_UID_FILTER`）
- 新增 `SUSFS_LOGI_RL` / `SUSFS_LOGE_RL` 限流日志宏
- 移除了 `getname_safe` / `putname_safe` 宏
- `susfs_switch_to_ksu_domain()` 不再需要 `__maybe_unused`（上游自己处理了）

### 4.2 风驰 / HMBIRD 调度

```bash
patch -p1 -F 3 --forward < $PATCHES/fengchi_oneplus_13_b.patch
```

**必须用 `_b` 版本**（对应 `oneplus_13_b.xml` 基线），别的机型那份对不上。

这个 patch 有 67 个文件、585 KB，会同时改 `gki_defconfig`：删掉
`CONFIG_SLIM_SCHED` 和 `CONFIG_SCHED_CLASS_EXT`，加上 `CONFIG_HMBIRD_SCHED`。

### 4.3 Unicode 不可见字符绕过修复

```bash
patch -p1 -F 3 --forward < $PATCHES/unicode_6.1+.patch
```

改的是 `fs/unicode/mkutf8data.c`，删掉 `ignore_init()`，然后重新生成
`utf8data.c_shipped`。

### 4.4 BBRv3 拥塞控制

```bash
patch -p1 -F 3 --forward < $PATCHES/0001-net-tcp-backport-BBRv3-to-android15-6.6.patch
```

13 个文件，新增 `net/ipv4/tcp_bbr3.c`。

### 4.5 ntsync（容器 / Windows 程序同步原语）

```bash
patch -p1 -F 3 --forward < $PATCHES/ntsync_base.patch
patch -p1 -F 3 --forward < $PATCHES/ntsync_compat_android15-6.6.patch
```

第一个加 `drivers/misc/ntsync.c` 和 `include/uapi/linux/ntsync.h`；
第二个改 `drivers/misc/Kconfig` 和 `Makefile`，把驱动挂进去。

### 4.6 ghost task（防 `oplus_bsp_midas` 空指针）

```bash
patch -p1 -F 3 --forward < $PATCHES/ghost-task-for-midas.patch
```

在 `kernel/pid.c` 里造一个假的 `task_struct` 哨兵，给 midas 驱动用。
不打这个，开了 SysV IPC 之后可能开机崩在 `oplus_bsp_midas`。

### 4.7 BBG（基带保护）

BBG 不在 patch 里，要 clone 源码：

```bash
git clone --depth=1 https://github.com/vc-teahouse/Baseband-guard.git Baseband-guard

# 整个目录做软链，不要只链 Makefile/Kconfig
rm -rf security/baseband-guard
ln -s ../Baseband-guard security/baseband-guard

echo 'obj-$(CONFIG_BBG) += baseband-guard/' >> security/Makefile
```

**必须是整个目录的软链。** 只链 `Makefile` 和 `Kconfig` 的话，kbuild 进到
`security/baseband-guard/` 找不到 `baseband_guard.c`，会报：

```
No rule to make target 'security/baseband-guard/baseband_guard.o'
```

验证：

```bash
ls -l security/baseband-guard          # 应该是 -> ../Baseband-guard
ls security/baseband-guard/*.c         # 应该能看到 baseband_guard.c
```

`security/Kconfig` 的 `endmenu` 之前加：

```kconfig
source "security/baseband-guard/Kconfig"
```

---

## 5. 手工修正（patch 之外的必改项）

### 5.1 版本串固定

打开 `scripts/setlocalversion`，把**最后一行**：

```sh
echo "${KERNELVERSION}${file_localversion}${config_localversion}${LOCALVERSION}${scm_version}"
```

换成：

```sh
echo "6.6.118-android15-8-o-4k"
```

**为什么必须这样**：

- 保留 `CONFIG_LOCALVERSION_AUTO=y` → 会追加 `-ge1b346b6b4f4-dirty`，
  变成 `6.6.118-android15-8-o-4k-ge1b346b6b4f4-dirty`
- 关掉 AUTO → 会追加一个 `+`，变成 `6.6.118-android15-8-o-4k+`
- 这两种串都不是原厂值，**不能要**

**准确的原因（别被网上那些说法带偏）**：

`CONFIG_MODVERSIONS=y` 时，`kernel/module/version.c` 的 `same_magic()`
会**跳过 vermagic 的第一段**（内核版本串），只比较后面的
`SMP preempt mod_unload modversions aarch64`：

```c
int same_magic(const char *amagic, const char *bmagic, bool has_crcs)
{
	if (has_crcs) {
		amagic += strcspn(amagic, " ");
		bmagic += strcspn(bmagic, " ");
	}
	return strcmp(amagic, bmagic) == 0;
}
```

所以**版本串本身不是模块加载的判据**。本机实测就是证据：设备上有
136 个正在运行的 vendor 模块，它们的 vermagic 是
`6.6.118-android15-8-o-g1524d9b076be-4k`，跟内核的
`6.6.118-android15-8-o-4k` 根本不一样，照样加载成功。

那为什么还要钉死版本串？因为它影响这几件事：

1. `/lib/modules/<release>/` 的路径，`modprobe` 靠它找模块
2. Android 的 `vendor_boot` 第一阶段会按这个串决定加载哪套模块
3. OPLUS 自己的驱动里有字符串比较（`oplus_bsp_*` 系列）
4. 出问题时你没法一眼确认"跑的是不是我自己编的那个"

### 5.1b banner 里的构建者名字

`Linux version 6.6.118-android15-8-o-4k (root@你的电脑名) ...`
括号里那一段默认是"用户名@主机名"。如果你会把内核发出去，它会暴露电脑名。

编译前设两个环境变量就能换掉（脚本里对应 `config.sh` 的 `BUILD_USER_NAME`）：

```bash
export KBUILD_BUILD_USER=builder
export KBUILD_BUILD_HOST=builder
```

实测效果：

```text
改之前：Linux version 6.6.118-android15-8-o-4k (root@DESKTOP-XXXXX) ...
改之后：Linux version 6.6.118-android15-8-o-4k (builder@builder) ...
```

只影响 banner 字符串，不影响 ABI、不影响版本串、不影响模块加载。

**真正的开机判据是 `module_layout` 的 CRC**，不是 vermagic。
见第 8 节的 ABI 门禁。

### 5.2 SysV IPC 的 KABI 槽位

打开 `include/linux/sched.h`。

**(a)** 找到 `struct task_struct` 里的这两行，注释掉：

```c
#ifdef CONFIG_SYSVIPC
	struct sysv_sem			sysvsem;
	struct sysv_shm			sysvshm;
#endif
```

改成：

```c
#ifdef CONFIG_SYSVIPC
	// struct sysv_sem			sysvsem;
	// struct sysv_shm			sysvshm;
#endif
```

**(b)** 找到 `ANDROID_KABI_RESERVE(6); (7); (8);` 这三行，替换成：

```c
#ifdef CONFIG_SYSVIPC
	ANDROID_KABI_USE(6, struct sysv_sem sysvsem);
	_ANDROID_KABI_REPLACE(ANDROID_KABI_RESERVE(7); ANDROID_KABI_RESERVE(8), struct sysv_shm sysvshm);
#else
	ANDROID_KABI_RESERVE(6);
	ANDROID_KABI_RESERVE(7);
	ANDROID_KABI_RESERVE(8);
#endif
```

**为什么**：`struct task_struct` 的布局是 ABI 的一部分，厂商模块按固定偏移读字段。
直接开 `CONFIG_SYSVIPC` 会插两个成员进去，后面所有字段偏移全变 → 1080 个模块全错位
→ 卡第一屏。Android 预留了 `ANDROID_KABI_RESERVE(1..8)` 八个 8 字节槽位，
专门给这种情况用。

**槽位选择**：必须用 6/7/8。`ANDROID_KABI_RESERVE(1)` 已经被 `dmabuf_info` 占用，
用 1 会冲突。

### 5.3 SUSFS 的两个 `-Werror` 修复

**只对 v2.3.x 及更早版本需要这一步。v2.4.0 起上游已经自己处理了，跳过。**

先确认版本：

```bash
grep '^#define SUSFS_VERSION' include/linux/susfs.h
```

如果是 `v2.4.0` 或更新，**不要改**，直接跳到第 6 节。

如果输出是 `v2.3.0` 或更早，打开 `fs/susfs.c`，给这两个函数加 `__maybe_unused`：

```c
static __maybe_unused struct cred *susfs_switch_to_ksu_domain(void) { ... }
static __maybe_unused void susfs_restore_creds(struct cred *orig_cred) { ... }
```

不加的话，clang 18 + `CONFIG_WERROR=y` 会直接报错停下：

```
error: unused function 'susfs_switch_to_ksu_domain' [-Werror,-Wunused-function]
```

> `build/fixups.sh` 会自动判断版本：v2.4.x 以上跳过，v2.3.x 才加。

---

## 6. 生成内核配置

### 6.1 为什么不能直接用 `gki_defconfig`

ACK 自带的 `gki_defconfig` 是**纯 GKI** 配置，不是 OnePlus 的 vendor 配置。
直接用它编出来的内核，`CFI_CLANG` / `SHADOW_CALL_STACK` / `KASAN_HW_TAGS`
这些关键项都是关的，`module_layout` 的 CRC 会和设备对不上。

**正确的基线是原厂 `boot.img` 里内嵌的那份 config。**

### 6.2 从原厂 boot.img 提取基线 config

```bash
cd /work/oneplus13/kernel_platform/common

# 从 boot.img 里切出 kernel 段（header 4096 字节，偏移 8 处是 kernel_size）
python3 - <<'PY'
import struct
src = '/mnt/d/OOS/17.0.0.102/images/boot.img'
raw = open(src, 'rb').read()
h = raw[:4096]
ksize, = struct.unpack('<I', h[8:12])
open('/tmp/stock_kernel.bin', 'wb').write(raw[4096:4096+ksize])
print('kernel_size =', ksize)
PY

# 提取内嵌配置
./scripts/extract-ikconfig /tmp/stock_kernel.bin > /tmp/stock17.cfg
grep -c '^CONFIG_' /tmp/stock17.cfg
```

期望 **6184** 个 CONFIG 键（其中 2252 个是 `=y`）。这份文件是后面校验用的"标准答案"。

### 6.3 合并功能配置片段

在 `arch/arm64/configs/gki_defconfig` 末尾追加。下面是**全功能版**用的：

```text
# --- BakaSU ---
CONFIG_KSU=y
CONFIG_KSU_MULTI_MANAGER_SUPPORT=y
CONFIG_KSU_TOOLKIT_SUPPORT=y
CONFIG_KSU_FULL_NAME_FORMAT="%TAG_NAME%-%COMMIT_SHA%"

# --- SUSFS ---
CONFIG_KSU_SUSFS=y
CONFIG_KSU_SUSFS_SUS_PATH=y
CONFIG_KSU_SUSFS_SUS_MAP=y
CONFIG_KSU_SUSFS_SUS_MOUNT=y
CONFIG_KSU_SUSFS_SUS_KSTAT=y
CONFIG_KSU_SUSFS_SPOOF_UNAME=y
CONFIG_KSU_SUSFS_ENABLE_LOG=y
CONFIG_KSU_SUSFS_HIDE_KSU_SUSFS_SYMBOLS=y
CONFIG_KSU_SUSFS_SPOOF_CMDLINE_OR_BOOTCONFIG=y
CONFIG_KSU_SUSFS_OPEN_REDIRECT=y

# --- BBG ---
CONFIG_BBG=y
CONFIG_LSM="landlock,lockdown,yama,loadpin,safesetid,selinux,smack,tomoyo,apparmor,bpf,baseband_guard"
# CONFIG_BBG_BLOCK_BOOT is not set
# CONFIG_BBG_BLOCK_RECOVERY is not set

# --- 符号导出 ---
# CONFIG_TRIM_UNUSED_KSYMS is not set

# --- NETFILTER ---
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
CONFIG_NETFILTER_XT_SET=y
CONFIG_NF_NAT=y
CONFIG_NF_NAT_MASQUERADE=y
CONFIG_NETFILTER_XT_TARGET_MASQUERADE=y
CONFIG_IP_NF_IPTABLES=y
CONFIG_IP_NF_FILTER=y
CONFIG_IP_NF_NAT=y
CONFIG_IP_NF_TARGET_MASQUERADE=y
CONFIG_IP_NF_MANGLE=y
CONFIG_IP_NF_TARGET_TTL=y
CONFIG_IP_NF_MATCH_TTL=y
CONFIG_NETFILTER_XT_MATCH_TTL=y
CONFIG_IP6_NF_IPTABLES=y
CONFIG_IP6_NF_FILTER=y
CONFIG_IP6_NF_MANGLE=y
CONFIG_IP6_NF_NAT=y
CONFIG_IP6_NF_TARGET_MASQUERADE=y
CONFIG_NETFILTER_XT_TARGET_HL=y
CONFIG_NETFILTER_XT_MATCH_HL=y
CONFIG_IP6_NF_MATCH_HL=y
CONFIG_IP6_NF_TARGET_HL=y
CONFIG_NETFILTER_XT_TARGET_TPROXY=y
CONFIG_NETFILTER_XT_MATCH_BPF=y
CONFIG_NETFILTER_XT_TARGET_CT=y
CONFIG_NETFILTER_XT_MATCH_CONNTRACK=y
CONFIG_NF_CONNTRACK=y
CONFIG_NETFILTER_XT_TARGET_LOG=y
CONFIG_NETFILTER_XT_MATCH_RECENT=y
CONFIG_NETFILTER_XT_MATCH_ADDRTYPE=y
CONFIG_NF_LOG_SYSLOG=y
CONFIG_NF_LOG_IPV6=y
CONFIG_MACVLAN=y
# CONFIG_MACVTAP is not set

# --- CCM / BBRv3 ---
CONFIG_TCP_CONG_ADVANCED=y
CONFIG_TCP_CONG_CUBIC=y
CONFIG_TCP_CONG_BBR=y
CONFIG_TCP_CONG_BBR3=y
CONFIG_DEFAULT_TCP_CONG="cubic"
CONFIG_NET_SCH_FQ=y
CONFIG_NET_SCH_FQ_CODEL=y
CONFIG_NET_SCH_HTB=y
CONFIG_INET_ECN=y
CONFIG_IP_ECN=y
CONFIG_TCP_ECN=y
CONFIG_IPV6_ECN=y
CONFIG_NETFILTER_XT_MATCH_ECN=y
CONFIG_IP_NF_MATCH_ECN=y
CONFIG_IP_NF_TARGET_ECN=y

# --- UNICODE ---
CONFIG_UNICODE=y

# --- HMBIRD ---
CONFIG_HMBIRD_SCHED=y
# CONFIG_SCHED_CLASS_EXT is not set
# CONFIG_SLIM_SCHED is not set

# --- DROID_SPACES ---
CONFIG_NTSYNC=y
CONFIG_SYSVIPC=y
CONFIG_SYSVIPC_SYSCTL=y
CONFIG_POSIX_MQUEUE=y
CONFIG_NAMESPACES=y
CONFIG_IPC_NS=y
CONFIG_UTS_NS=y
CONFIG_PID_NS=y
CONFIG_NET_NS=y
CONFIG_USER_NS=y
CONFIG_CGROUPS=y
CONFIG_CGROUP_FREEZER=y
CONFIG_DEVTMPFS=y
CONFIG_OVERLAY_FS=y
CONFIG_TMPFS_XATTR=y
CONFIG_TMPFS_POSIX_ACL=y
```

### 6.4 生成 `.config`

```bash
KP=/work/oneplus13/kernel_platform
export PATH="$KP/prebuilts/clang/host/linux-x86/clang-r510928/bin:$PATH"
export PATH="$KP/prebuilts/kernel-build-tools/linux-x86/bin:$PATH"
export ARCH=arm64 LLVM=1 LLVM_IAS=1 CC=clang LD=ld.lld AR=llvm-ar NM=llvm-nm
export OBJCOPY=llvm-objcopy OBJDUMP=llvm-objdump STRIP=llvm-strip READELF=llvm-readelf
export KCFLAGS="-Wno-error -fno-stack-protector -D__ANDROID_COMMON_KERNEL__"

cd "$KP/common"
make O=out ARCH=arm64 gki_defconfig
make O=out ARCH=arm64 olddefconfig
```

> **必须用 prebuilts 里的 clang**。用系统 clang 跑 `olddefconfig` 会让 `cc-option`
> 探测全部失败，静默删掉 `CFI_CLANG` / `SHADOW_CALL_STACK` / `KASAN_HW_TAGS` /
> `DYNAMIC_SCS` / `UNWIND_TABLES`，全程**没有任何报错**，但编出来的内核必然开不了机。

### 6.5 校验关键项

```bash
for k in CONFIG_CFI_CLANG CONFIG_SHADOW_CALL_STACK CONFIG_KASAN_HW_TAGS \
         CONFIG_DYNAMIC_SCS CONFIG_UNWIND_TABLES CONFIG_MODVERSIONS \
         CONFIG_KSU CONFIG_BBG CONFIG_HMBIRD_SCHED CONFIG_NTSYNC \
         CONFIG_TCP_CONG_BBR3 CONFIG_IP6_NF_TARGET_MASQUERADE; do
  grep -q "^$k=y" out/.config && echo "OK   $k" || echo "MISS $k"
done
```

12 行全是 `OK` 才能继续。任何一行 `MISS` 都说明补丁没打上或 Kconfig 没挂进去。

### 6.6 和原厂配置对比（推荐）

```bash
# 原厂 =y、我们不是 y 的（应该为空）
comm -23 <(grep '^CONFIG_.*=y$' /tmp/stock17.cfg | sort -u) \
         <(grep '^CONFIG_.*=y$' out/.config  | sort -u)
```

有输出就说明降级了原厂功能。本次全功能版的对比结果：**0 项降级**。

---

## 7. 编译

```bash
cd /work/oneplus13/kernel_platform/common
make O=out ARCH=arm64 -j6 Image
```

产物：`out/arch/arm64/boot/Image`

### 7.1 并发数怎么选

| 磁盘 | 建议 `-j` |
| --- | --- |
| SSD / NVMe | 物理核心数（12 核就 `-j12`） |
| 机械硬盘（HDD） | **6**，最多 8 |
| WSL2 + 机械盘 | **6**，并且要加重试循环 |

机械盘上 `-j12` 会随机报：

```
unable to rename temporary 'xxx.tmp': No such file or directory
```

或者：

```
make[3]: *** No rule to make target 'xxx.o'. Stop.
```

这不是代码问题，是文件系统竞态。用 `-j6` 并加重试循环：

```bash
for i in $(seq 1 10); do
    make O=out ARCH=arm64 -j6 Image 2>&1 | tee /tmp/build.log
    [ "${PIPESTATUS[0]}" -eq 0 ] && break
    grep -qE 'unable to rename temporary' /tmp/build.log || exit 1
    echo "rename 竞态，第 $i 次重试"; sleep 3
done
```

只有 `rename` 竞态才值得重试。其他编译错误重试多少次都一样，直接停下来看日志。

### 7.2 编译耗时参考

| 硬件 | 首次编译 | 增量 |
| --- | --- | --- |
| 12 核 + 机械盘 | 约 35~60 分钟 | 2~10 分钟 |
| 12 核 + SSD | 约 12~20 分钟 | 1~3 分钟 |

首次编译慢是因为要生成 `utf8data.c`（Unicode 表，很大）、编译全部驱动。

---

## 8. ABI 门禁（最重要的一步）

### 8.1 为什么必须做

内核和厂商模块之间靠**符号 CRC** 绑定。每个 `.ko` 里都记着它期望的每个符号的 CRC 值。
内核导出的 CRC 对不上，模块加载就被拒绝，系统起不来 —— 表现就是**卡第一屏**。
提前在电脑上比一遍，比刷完再救砖省事得多。

### 8.2 从原厂固件解出三个分区的模块

开机一共加载 **1080** 个模块，分布在三处：

| 分区 | 数量 | 怎么解 |
| --- | --- | --- |
| `vendor_boot.img` 的 ramdisk | 520 | lz4 解压 + cpio 展开 |
| `vendor_dlkm.img`（ext4） | 464 | `debugfs -R "rdump /lib/modules ..."` |
| `system_dlkm.img`（erofs） | 96 | `fsck.erofs --extract=...` |

**三个都要解**。只查 `vendor_dlkm` 会漏掉 776 个符号——
`ipc_log_string`、`qcom_smem_get`、`panel_event_notifier_register` 这些是由
ramdisk 里的 `smem.ko`、`qcom_ipc_logging.ko` 导出的。

一条命令搞定（完整脚本见 附录 A）：

```bash
bash extract-vendor-modules.sh /mnt/d/OOS/17.0.0.102/images /tmp/mods
find /tmp/mods -name '*.ko' | wc -l     # 应该是 1080
```

### 8.3 跑门禁

```bash
bash abi-gate.sh out/vmlinux.symvers /tmp/mods
```

完整脚本见 附录 B。**这是整个流程里最重要的一步**，
没有它你就是在盲刷。

期望输出：

```
内核导出符号   : 16458          # 0138 版；1400 版是 16447
模块导出符号   : 46501
待检模块总数   : 1080

=== vendor_boot_ramdisk : 520 个模块 ===
  module_layout : {'0x4e276f37': 520}
  干净 520 / 520 | CRC 不符 0 | 符号缺失 0

=== vendor_dlkm : 464 个模块 ===
  干净 464 / 464 | CRC 不符 0 | 符号缺失 0

=== system_dlkm : 96 个模块 ===
  干净 96 / 96 | CRC 不符 0 | 符号缺失 0

合计：干净 1080 / 1080 | CRC 不符 0 | 符号缺失 0
module_layout 分布：{'0x4e276f37': 1080}

门禁结果: PASS ✔ 可以刷
```

**只有 PASS 才能刷。** FAIL 就说明内核 ABI 不对，刷了必定卡第一屏。

### 8.4 门禁的两个坑

1. **CRC 带 `0x` 前缀**：`vmlinux.symvers` 里是 `0x4e276f37`，模块 `__versions`
   里是裸的 `4e276f37`。不归一化会报几千个假 mismatch。
2. **必须合并三个分区的模块导出表**：否则模块间互相引用的符号会被判成 `unresolved`。

---

## 9. 打包

### 9.1 打 boot.img（fastboot 用）

```bash
bash repack-boot.sh /mnt/d/OOS/17.0.0.102/images/boot.img \
     out/arch/arm64/boot/Image  boot-new.img
```

完整脚本见 附录 C。

它做的事：

```
[header 4096B] [新 kernel] [补齐到 4096] [原厂 vbmeta] [补齐] [AVB footer 64B]
```

- 保留原厂 header 和 AVB footer，只换 kernel 段
- header 的 `kernel_size` 改成新值
- AVB footer 的 `orig_size` / `vbmeta_offset` 同步到新偏移
- 文件补齐到 **100,663,296 字节**（和 `boot_a` 分区精确一致）

### 9.2 打 AK3 zip（管理器 / recovery 用）

```bash
bash make-ak3.sh out/arch/arm64/boot/Image ./out 20261130-2231 \
     AK3_BakaSU 4k /path/to/BakaSU_xxx.apk
```

生成的 zip 可以：

- 丢进 BakaSU 管理器 → 模块 → 从本地安装
- recovery 里 sideload / 直接选包安装

### 9.3 校验和

```bash
sha256sum boot-new.img Image AK3_BakaSU_*.zip
```

记下来，刷之前再核一遍。

---

## 10. 刷入与回滚

最短路径（Windows，bootloader 已解锁）：

```powershell
cd C:\Users\<你>\platform-tools
.\adb.exe reboot bootloader
.\fastboot.exe devices
.\fastboot.exe flash boot D:\path\to\boot-new.img
.\fastboot.exe reboot
```

验证：

```bash
adb shell su -c 'cat /proc/version'   # 应为 6.6.118-android15-8-o-4k (builder@builder)
adb shell su -c id        # 应为 uid=0(root)
```

> **别用 `uname -r`**。装了 `device_faker` 或开了 SUSFS 的 `SPOOF_UNAME` 之后，
> 普通 shell 的 `uname -r` 会显示原厂串 `...-gc4127a25dcf-...-4k`，
> 看起来像"刷回原厂了"。`/proc/version` 才是真的。

回滚（数据不受影响）：

```powershell
.\fastboot.exe flash boot D:\OOS\17.0.0.102\images\boot.img
.\fastboot.exe reboot
```

### 10.1 怎么确认手里那个 `boot.img` 是真原厂

不要看文件名。`dd` 出来的备份是**当前在跑的内核**，如果你当时跑的是自编内核，
备份出来的就是自编内核——哪怕它叫 `boot_backup_stock.img`。

看 banner 里的主机名，这段 ASCII 直接躺在 boot.img 里：

```text
原厂 : ...-gc4127a25dcf-ab15863337-4k (kleaf@build-host)
自编 : ...-o-4k                      (builder@builder)
```

PowerShell 一行查：

```powershell
$t=[Text.Encoding]::GetEncoding(28591).GetString([IO.File]::ReadAllBytes('boot.img'))
[regex]::Match($t,'Linux version 6\.6\.\d+\S*\s+\([^\)]{1,40}\)').Value
```

`flash/flash.ps1 -Mode Rescue` 已经内置这个检查，看到 `builder@builder` 会直接拒绝。

---

## 11. 常见报错速查

| 报错 | 原因 | 解决 |
| --- | --- | --- |
| `unable to rename temporary ... No such file or directory` | 机械盘并发竞态 | 降到 `-j6`，加重试循环 |
| `savedefconfig does not match ... gki_defconfig` | 改过 defconfig 没同步 | `make O=out savedefconfig && cp out/defconfig arch/arm64/configs/gki_defconfig` |
| `fatal error: 'uapi/app_profile.h' file not found` | BakaSU 的 uapi 没复制 / 软链是断的 | 见 3.2、3.4 |
| `error: unused function 'susfs_switch_to_ksu_domain'` | 缺 `__maybe_unused` | 见 5.3 |
| `You should use BakaSU as a git submodule` | Kbuild 的检查没删 | 见 3.5 |
| `cc-option` 全部失败、`CFI_CLANG` 变成 n | 用了系统 clang | 用 prebuilts 里的 clang-r510928 |
| `scripts/extract-ikconfig: not found` | 不在源码根目录 | `cd kernel_platform/common` 再跑 |
| `No space left on device` | 磁盘满 | 至少留 80 GB |
| `dpkg was interrupted...` | 上次 apt 中断 | `sudo dpkg --configure -a` 再装 |
| `fsck.erofs: command not found` | 没装 erofs-utils | `sudo apt install -y erofs-utils` |
| `debugfs: command not found` | 没装 e2fsprogs | `sudo apt install -y e2fsprogs` |
| 门禁 `module_layout 0xedf6731b`（应为 `0x4e276f37`） | 配置基线错了 | 见 6.1~6.5 重做配置 |
| 门禁一堆 `CRC 不符` | 配置基线错了，或补丁改了结构体 | 同上；检查 5.2 的 KABI 槽位 |
| 门禁一堆 `符号缺失` | 没解 vendor_boot ramdisk 的模块 | 三个分区都要解，见 8.2 |
| 编译卡在某个 `.o` 很久 | 机械盘 IO 抢占 | 关掉其他大 IO 程序，或换 SSD |
| `ld.lld: error: undefined symbol: xxx` | 补丁没打全 / 配置缺依赖 | 反查该符号属于哪个 Kconfig |
| `repo: command not found` | `~/bin` 没进 PATH | `source ~/.bashrc` |
| `repo sync` 一直卡 0% | 网络 / 代理 | 换网络；`-j4` |
| `Permission denied (publickey)` | 用了 SSH 地址 | 全部换 HTTPS 地址 |
| `KernelSU: version mismatch` | `KSU_VERSION` 不对 | 见 3.5；应为 `30700 + 提交数`（当前 35294） |
| `zram_any_enabled: command not found` | 函数定义在 `zram.sh`，但 source 得太晚 | 见 PITFALLS 9.14；把三个 `source` 提到环境检查之前 |
| `这个文件是自编内核，不是原厂 boot` | 救砖时选错了镜像 | 见 10.1；用固件包里的 `images/boot.img` |
| `getprop verifiedbootstate` 返回 `green` | SUSFS 伪装了 cmdline | 见 PITFALLS 9.15；看 `fastboot getvar unlocked` |

---

## 12. 环境信息（本次验证用的机器）

| 项 | 值 |
| --- | --- |
| 宿主系统 | Windows 10 19045 |
| 虚拟化 | WSL2 |
| 发行版 | Ubuntu 24.04.5 LTS |
| CPU | 12 核 |
| 内存 | 15 GB（WSL 分到 12 GB） |
| 磁盘 | 500 GB 机械盘（WDC WD5000AZLX），VHDX 放在 D: |
| 工作目录 | `/work/oneplus13` |
| 并发 | `-j6` + 重试循环 |
| 首次编译（全新源码） | 约 40 分钟 |
| 增量编译（改配置 / 换补丁） | **实测 7 分 58 秒**（2026-12-03） |

机械盘是这套配置里最大的短板。有条件换 SSD，编译时间能砍一半以上。

> **"40 分钟"和"8 分钟"差在哪**：首次编译要把 3000+ 个 `.o` 全编一遍；
> 之后只要不改动大量头文件，`make` 只会重编受影响的部分。
> 换 SUSFS 版本、改 config、改 banner 都属于增量，8 分钟左右。
> 跑 `--clean` 或者 `repo sync` 拉到新源码之后，又会回到 40 分钟。

---

## 附录：三个工具脚本

下面三个脚本是上面流程里用到的工具，完整贴在这里，复制保存成对应文件名即可（`chmod +x` 后直接跑）。

### 附录 A — 解出三个分区的模块

保存成 `extract-vendor-modules.sh`，`chmod +x` 后运行。

```bash
#!/usr/bin/env bash
#
#  从原厂固件包里解出三个分区的 .ko 模块，供 ABI 门禁比对
#
#  为什么要三个分区：
#    开机一共要加载 1080 个模块，分散在三处。只查 vendor_dlkm 会漏掉
#    776 个符号（smem.ko / qcom_ipc_logging.ko 在 vendor_boot 的 ramdisk 里）。
#
#  用法：extract-vendor-modules.sh <原厂固件 images 目录> <输出目录>
#
#  需要的工具：lz4（vendor_boot 的 ramdisk）、debugfs（ext4 的 vendor_dlkm）、
#              fsck.erofs（erofs 的 system_dlkm）
#

set -uo pipefail

IMG_DIR="${1:?用法: extract-vendor-modules.sh <固件 images 目录> <输出目录>}"
OUT="${2:?}"

[ -d "$IMG_DIR" ] || { echo "找不到固件目录: $IMG_DIR"; exit 1; }

ok()   { printf '   \033[32m✔\033[0m %s\n' "$*"; }
info() { printf '   \033[2m·\033[0m %s\n' "$*"; }
warn() { printf '   \033[33m!\033[0m %s\n' "$*"; }

count_ko() { find "$1" -name '*.ko' 2>/dev/null | wc -l; }

mkdir -p "$OUT"

# ---------------------------------------------------------------------------
# 1. vendor_boot.img → vendor_ramdisk（第一阶段 520 个模块）
#
#    vendor_boot 是 vendor_boot v4 格式：header(2128) + kernel + ramdisk + dtb。
#    ramdisk 是 lz4 legacy 压缩的 cpio。
# ---------------------------------------------------------------------------
VBOOT="$IMG_DIR/vendor_boot.img"
D1="$OUT/vendor_boot_ramdisk"
if [ -d "$D1" ] && [ "$(count_ko "$D1")" -gt 0 ]; then
	ok "vendor_boot_ramdisk：已存在 $(count_ko "$D1") 个 .ko"
elif [ ! -f "$VBOOT" ]; then
	warn "找不到 $VBOOT"
else
	info "解 vendor_boot.img ..."
	mkdir -p "$D1"
	python3 - "$VBOOT" /tmp/_vramdisk.bin <<'PY'
import struct, sys
p, out = sys.argv[1], sys.argv[2]
f = open(p, 'rb')
h = f.read(4096)
if h[:8] != b'VNDRBOOT':
    sys.exit("不是 vendor_boot 镜像")
page, = struct.unpack('<I', h[12:16])
vrs,  = struct.unpack('<I', h[24:28])
f.seek(page)
open(out, 'wb').write(f.read(vrs))
print(f"vendor_ramdisk {vrs} 字节")
PY
	if [ -s /tmp/_vramdisk.bin ]; then
		rm -rf /tmp/_vr && mkdir -p /tmp/_vr
		( cd /tmp/_vr
		  if lz4 -d -c /tmp/_vramdisk.bin > /tmp/_vr.cpio 2>/dev/null; then
			cpio -idm --quiet < /tmp/_vr.cpio
		  else
			cpio -idm --quiet < /tmp/_vramdisk.bin
		  fi ) 2>/dev/null
		find /tmp/_vr -name '*.ko' -exec cp -f {} "$D1/" \; 2>/dev/null
		n="$(count_ko "$D1")"
		[ "$n" -gt 0 ] && ok "vendor_boot_ramdisk：$n 个 .ko" || warn "vendor_boot_ramdisk：没解出 .ko"
	fi
fi

# ---------------------------------------------------------------------------
# 2. vendor_dlkm.img → ext4（第二阶段主体 464 个模块）
# ---------------------------------------------------------------------------
VDLKM="$IMG_DIR/vendor_dlkm.img"
D2="$OUT/vendor_dlkm"
if [ -d "$D2" ] && [ "$(count_ko "$D2")" -gt 0 ]; then
	ok "vendor_dlkm：已存在 $(count_ko "$D2") 个 .ko"
elif [ ! -f "$VDLKM" ]; then
	warn "找不到 $VDLKM"
else
	info "解 vendor_dlkm.img（ext4）..."
	mkdir -p "$D2"
	debugfs -R "rdump /lib/modules $D2" "$VDLKM" >/dev/null 2>&1
	n="$(count_ko "$D2")"
	[ "$n" -gt 0 ] && ok "vendor_dlkm：$n 个 .ko" || warn "vendor_dlkm：没解出 .ko（需要 e2fsprogs 的 debugfs）"
fi

# ---------------------------------------------------------------------------
# 3. system_dlkm.img → erofs（96 个模块）
# ---------------------------------------------------------------------------
SDLK="$IMG_DIR/system_dlkm.img"
D3="$OUT/system_dlkm"
if [ -d "$D3" ] && [ "$(count_ko "$D3")" -gt 0 ]; then
	ok "system_dlkm：已存在 $(count_ko "$D3") 个 .ko"
elif [ ! -f "$SDLK" ]; then
	warn "找不到 $SDLK"
elif ! command -v fsck.erofs >/dev/null 2>&1; then
	warn "没有 fsck.erofs，跳过 system_dlkm（sudo apt install erofs-utils）"
else
	info "解 system_dlkm.img（erofs）..."
	mkdir -p "$D3"
	fsck.erofs --extract="$D3" "$SDLK" >/dev/null 2>&1
	n="$(count_ko "$D3")"
	[ "$n" -gt 0 ] && ok "system_dlkm：$n 个 .ko" || warn "system_dlkm：没解出 .ko"
fi

echo
total=$(( $(count_ko "$D1") + $(count_ko "$D2") + $(count_ko "$D3") ))
ok "合计 $total 个模块（预期 1080）"
[ "$total" -ge 1000 ] || warn "数量偏少，门禁结果可能不准"
```

### 附录 B — ABI 门禁

保存成 `abi-gate.sh`。**退出码 0 = 可以刷，1 = 刷了开不了机。**

```bash
#!/usr/bin/env bash
#
#  ABI 门禁 —— 判断这个内核刷上去会不会卡第一屏
#
#  原理：
#    厂商那 1080 个 .ko 里，每个都记录了它期望的内核符号 CRC
#    （编译时算出来的，写在 ELF 的 __versions 段里）。
#    如果新内核导出的同名符号 CRC 对不上，模块加载就会被拒绝，
#    系统起不来 —— 表现就是"卡第一屏"。
#    所以刷之前先在电脑上离线比一遍，比刷完再救砖省事得多。
#
#  用法：
#    abi-gate.sh <vmlinux.symvers> <模块根目录> [日志]
#
#    <模块根目录> 下应有 vendor_boot_ramdisk/ vendor_dlkm/ system_dlkm/ 三个子目录
#    （用 extract-vendor-modules.sh 生成）。也兼容只给一个扁平目录。
#
#  退出码：0 = PASS（可以刷）  1 = FAIL（刷了开不了机）
#

set -uo pipefail

SYMV="${1:-}"
VDIR="${2:-}"
LOGF="${3:-/dev/null}"

if [ -z "$SYMV" ] || [ ! -f "$SYMV" ]; then
	echo "用法: abi-gate.sh <vmlinux.symvers> <模块根目录> [日志]" >&2
	exit 2
fi
if [ -z "$VDIR" ] || [ ! -d "$VDIR" ]; then
	echo "模块目录不存在: $VDIR" >&2
	exit 2
fi

python3 - "$SYMV" "$VDIR" <<'PY' 2>&1 | tee -a "$LOGF"
import sys, os, glob, struct, subprocess, collections

symv, vdir = sys.argv[1], sys.argv[2]

# ---------------------------------------------------------------------------
# 分区发现：优先用三个子目录，退化成一个扁平目录
# ---------------------------------------------------------------------------
PARTS = [
    ("vendor_boot_ramdisk", os.path.join(vdir, "vendor_boot_ramdisk")),
    ("vendor_dlkm",         os.path.join(vdir, "vendor_dlkm")),
    ("system_dlkm",         os.path.join(vdir, "system_dlkm")),
]
if not any(os.path.isdir(d) for _, d in PARTS):
    PARTS = [("all", vdir)]

# ---------------------------------------------------------------------------
# 读内核导出符号表
#
# vmlinux.symvers 每行是：  CRC<TAB>符号名<TAB>模块名<TAB>导出类型
# CRC 带 0x 前缀，模块 __versions 里是裸十六进制，必须归一化后再比。
# 不归一化会报几千个假 mismatch。
# ---------------------------------------------------------------------------
kern = {}
for line in open(symv, errors='replace'):
    p = line.rstrip('\n').split('\t')
    if len(p) >= 2 and p[1]:
        crc = p[0].strip().lower()
        if crc.startswith('0x'):
            crc = crc[2:]
        kern[p[1]] = crc.zfill(8)

# ---------------------------------------------------------------------------
# 收集模块，并把"模块自己导出的符号"也并成一张表
#
# 为什么必须这样：smem.ko 导出 qcom_smem_get，qcom_ipc_logging.ko 导出
# ipc_log_string，其他模块引用它们。如果只比内核导出表，这些引用会被
# 误判成 unresolved。
# ---------------------------------------------------------------------------
per_part = []
for label, d in PARTS:
    files = sorted(glob.glob(os.path.join(d, '**', '*.ko'), recursive=True))
    per_part.append((label, files))

allfiles = [f for _, fs in per_part for f in fs]
if not allfiles:
    print(f"FAIL: {vdir} 下没有 .ko 文件")
    sys.exit(1)

mod_exports = set()
for f in allfiles:
    out = subprocess.run(['nm', '-g', '--defined-only', f],
                         capture_output=True, text=True, errors='replace').stdout
    for l in out.splitlines():
        p = l.split()
        if len(p) == 3:
            mod_exports.add(p[2])

print(f"内核导出符号   : {len(kern)}")
print(f"模块导出符号   : {len(mod_exports)}")
print(f"待检模块总数   : {len(allfiles)}")

grand_bad = grand_miss = grand_ok = 0
layout_crcs = collections.Counter()
miss_counter = collections.Counter()
all_bad = []

def parse_versions(ko):
    """从 ELF 的 __versions 段读出 [(crc_int, symbol_name), ...]"""
    out = subprocess.run(['readelf', '-x', '__versions', ko],
                         capture_output=True, text=True, errors='replace').stdout
    blob = b''
    for line in out.splitlines():
        if line.startswith('  0x'):
            hx = ''.join(line.split()[1:5])
            if len(hx) == 32:
                try:
                    blob += bytes.fromhex(hx)
                except ValueError:
                    pass
    ents = []
    for off in range(0, len(blob), 64):
        ent = blob[off:off + 64]
        if len(ent) < 64:
            break
        crc = struct.unpack('<I', ent[:4])[0]
        name = ent[8:].split(b'\0')[0].decode('latin1', 'replace')
        if name:
            ents.append((crc, name))
    return ents

for label, files in per_part:
    if not files:
        print(f"\n=== {label} : 0 个模块（跳过）===")
        continue
    ok = bad = miss = 0
    local_layout = collections.Counter()
    local_bad = []
    for ko in files:
        m_bad = m_miss = 0
        for crc, name in parse_versions(ko):
            if name == 'module_layout':
                local_layout[hex(crc)] += 1
                layout_crcs[hex(crc)] += 1
            expect = kern.get(name)
            if expect is None:
                if name in mod_exports:
                    continue
                m_miss += 1
                miss_counter[name] += 1
            elif expect != format(crc, '08x'):
                m_bad += 1
        if m_bad or m_miss:
            local_bad.append((os.path.basename(ko), m_bad, m_miss))
        else:
            ok += 1
        bad += m_bad
        miss += m_miss

    print(f"\n=== {label} : {len(files)} 个模块 ===")
    print(f"  module_layout : {dict(local_layout)}")
    print(f"  干净 {ok} / {len(files)} | CRC 不符 {bad} | 符号缺失 {miss}")
    for n, b, m in local_bad[:15]:
        print(f"    BAD  {n:<42} CRC不符={b:<4} 缺失={m}")
    if len(local_bad) > 15:
        print(f"    ... 还有 {len(local_bad) - 15} 个")

    grand_ok += ok
    grand_bad += bad
    grand_miss += miss
    all_bad.extend(local_bad)

print()
print("=" * 62)
print(f"合计：干净 {grand_ok} / {len(allfiles)} | CRC 不符 {grand_bad} | 符号缺失 {grand_miss}")
print(f"module_layout 分布：{dict(layout_crcs)}")

EXPECT_LAYOUT = '0x4e276f37'   # OnePlus 13 CPH2653_17.0.0.102 原厂值
if layout_crcs and EXPECT_LAYOUT not in layout_crcs:
    print(f"注意：module_layout 不等于原厂的 {EXPECT_LAYOUT}，"
          f"说明结构体布局变了，刷上去必定卡第一屏")

if miss_counter:
    print("\n缺失符号 TOP 10（内核没导出，模块却要用）：")
    for n, c in miss_counter.most_common(10):
        print(f"  {n:<46} x{c}")

passed = (grand_bad == 0 and grand_miss == 0
          and (not layout_crcs or EXPECT_LAYOUT in layout_crcs))
print()
print("门禁结果:", "PASS ✔ 可以刷" if passed else "FAIL ✘ 刷了会开不了机")
sys.exit(0 if passed else 1)
PY
```

### 附录 C — 重打包 boot.img

保存成 `repack-boot.sh`。保留原厂 header 与 AVB footer，只替换 kernel 段。

```bash
#!/usr/bin/env bash
#
#  把裸 Image 塞回原厂 boot.img，得到可以 fastboot flash 的镜像
#
#  关键点：必须保留原厂的 header 和 AVB footer，只换内核那一段。
#          AVB footer 里的 orig_size 必须等于 vbmeta_offset，否则校验不过。
#
#  用法：repack-boot.sh <原厂boot.img> <新Image> <输出boot.img>
#

set -euo pipefail

STOCK="${1:?用法: repack-boot.sh <原厂boot.img> <新Image> <输出>}"
NEWK="${2:?}"
OUT="${3:?}"

[ -f "$STOCK" ] || { echo "找不到原厂 boot: $STOCK"; exit 1; }
[ -f "$NEWK" ]  || { echo "找不到 Image: $NEWK"; exit 1; }

python3 - "$STOCK" "$NEWK" "$OUT" <<'PY'
import sys, struct

stock, newk, out = sys.argv[1], sys.argv[2], sys.argv[3]
s = open(stock, 'rb').read()
k = open(newk, 'rb').read()

PAGE = 4096
TOTAL = len(s)

if s[:8] != b'ANDROID!':
    sys.exit("原厂 boot 不是 Android boot image")

hdr = bytearray(s[:PAGE])

# AVB footer 在最后 64 字节
foot = bytearray(s[-64:])
vb_off, = struct.unpack('>Q', foot[12:20])
vb_sz,  = struct.unpack('>Q', foot[28:36])

if vb_off == 0 or vb_sz == 0:
    sys.exit("原厂 boot 没有 AVB footer，无法安全重打包")

new_ksize = len(k)
kpad = (new_ksize + PAGE - 1) // PAGE * PAGE
new_vb_off = PAGE + kpad

if new_vb_off + vb_sz > TOTAL - 64:
    sys.exit(f"新内核太大：需要 {new_vb_off + vb_sz} 字节，分区只有 {TOTAL}")

# header: 内核大小
struct.pack_into('<I', hdr, 8, new_ksize)

body = bytearray(hdr) + k + b'\x00' * (kpad - new_ksize)
body += s[vb_off:vb_off + vb_sz]

# footer: orig_size 和 vbmeta 位置都要改
struct.pack_into('>Q', foot, 12, new_vb_off)
struct.pack_into('>Q', foot, 20, new_vb_off)
struct.pack_into('>Q', foot, 28, vb_sz)

body += b'\x00' * (TOTAL - 64 - len(body)) + foot

open(out, 'wb').write(body)
print(f"内核 {new_ksize} 字节，对齐后 {kpad}，vbmeta 在 {new_vb_off}，总大小 {len(body)}")
PY

echo "生成: $OUT ($(stat -c%s "$OUT") 字节)"
```

---

## 13. ZRAM 压缩算法（lz4kd / lz4k / lz4k_oplus）

### 13.1 先搞清楚这台机器的 zram 是谁做的

**不要照抄别的机型。** 一加 13 的 `zram0` 不是通用 `zram.ko` 创建的。

先自己确认一遍（设备已 root）：

```bash
adb shell "su -c 'ls /vendor_dlkm/lib/modules/ | grep -i zram'"
# 期望只有这三个：
#   oplus_bsp_hybridswap_zram.ko
#   oplus_bsp_zram_opt.ko
#   oplus_bsp_zsmalloc.ko

adb shell "su -c 'grep -n \"^zram\" /vendor_dlkm/lib/modules/modules.load'"
# 期望：无输出（通用 zram 根本没被加载）

adb shell "su -c 'cat /proc/modules | grep -i zram'"
# 期望：oplus_bsp_hybridswap_zram ...
```

`/dev/zram0` 由 `oplus_bsp_hybridswap_zram.ko` 创建。通用 `zram.ko`
躺在 `system_dlkm` 里，但 `modules.load` 里没有它。

**所以「编一个 zram.ko 打进模块」这条路是死的**，硬塞还会和 OPLUS 模块抢 zram0。

### 13.2 为什么编进 Image 就够

OPLUS 模块的算法校验只看 crypto：

```c
// vendor/oplus/kernel/mm/hybridswap_zram/zcomp.c
bool zcomp_available_algorithm(const char *comp) {
    return crypto_has_comp(comp, 0, 0) == 1;
}
```

`backends[]` 那张表只影响 `cat comp_algorithm` 的显示。只要 crypto 里有
`lz4kd`，`echo lz4kd > /sys/block/zram0/comp_algorithm` 就能成功。

所以只需要：

1. 把 lz4kd 的源码 + Kconfig + Makefile 打进 `common/`
2. `CONFIG_CRYPTO_LZ4KD=y`
3. 编进 Image

不需要 `CONFIG_ZRAM_DEF_COMP`，也不需要任何 `.ko`。

### 13.3 源码从哪来

用 `Numbersf/SukiSU_patch`，脚本里锁了一个验证过的提交：

```bash
ZRAM_PATCH_REPO="https://github.com/Numbersf/SukiSU_patch.git"
ZRAM_PATCH_COMMIT="547ae94bcaec53d030398f857950c64662043a5d"
```

手工做法：

```bash
cd /work/oneplus13
git clone https://github.com/Numbersf/SukiSU_patch.git .patches/SukiSU_patch
cd .patches/SukiSU_patch
git checkout 547ae94bcaec53d030398f857950c64662043a5d

# 里面通常有 zram/ 或 lz4k/ 目录，把 .c/.h 复制进内核树
# 具体路径以该提交的实际结构为准
ls
```

脚本会自动做这件事（`build/zram.sh` 的 `zram_fetch_patches` / `zram_apply`）。

### 13.4 配置项

```ini
CONFIG_CRYPTO_LZ4K=y
CONFIG_CRYPTO_LZ4KD=y
CONFIG_LZ4KD_COMPRESS=y
```

`build/config.sh` 里对应：

```bash
FEAT_ZRAM_LZ4KD=1      # 默认只开这个
FEAT_ZRAM_LZ4K=0
FEAT_ZRAM_LZ4K_OPLUS=0
```

### 13.5 验证（编完先离线查）

```bash
# 1. Image 里有没有算法符号
strings out/arch/arm64/boot/Image | grep -c lz4kd
# 期望：> 0（实测 49 个符号）

# 2. 配置里有没有
grep -E 'CONFIG_(CRYPTO_LZ4KD|LZ4KD_COMPRESS)' out/.config

# 3. 刷机后在设备上查
adb shell "su -c 'grep -A2 \"name.*lz4kd\" /proc/crypto'"
# 期望：name : lz4kd / driver : lz4kd-generic
```

### 13.6 开机自动切换：`make-zram-module.sh`

编完 Image 后，`build.sh` 会调用 `build/make-zram-module.sh` 生成一个
**纯脚本**的 KernelSU 模块（里面没有任何 `.ko`）。

```bash
bash build/make-zram-module.sh out 20261203-1200 lz4kd 9126805504
#                            ↑输出目录  ↑构建时间  ↑算法  ↑容量(字节)
```

模块里有：

| 文件 | 作用 |
| --- | --- |
| `service.sh` | 开机看门狗：等 `sys.boot_completed=1`，盯 3 分钟，不对就补 |
| `action.sh` | 管理器里点「执行」= 立刻切一次，不用重启 |
| `config.prop` | 算法 / 容量 / 优先级 |

装法：

```bash
adb push out/ZRAM_lz4kd_20261203-1200.zip /data/local/tmp/zram.zip
adb shell "su -c 'ksud module install /data/local/tmp/zram.zip'"
adb reboot
```

重启后验证：

```bash
adb shell "su -c 'cat /sys/block/zram0/comp_algorithm; cat /proc/swaps; cat /data/local/tmp/zram-algo.log'"
```

期望：

```
lzo lzo-rle lz4 zstd lz4k zstdn zstdn_o [lz4kd]
/dev/block/zram0   partition   8912892   0   100
... 完成：lz4kd / 9126805504
... 稳定，退出
```

**两个必须知道的坑**（详见 PITFALLS.md 第 9 章）：

1. `swapon -p` 不能走 BusyBox（不支持 `-p`），必须显式用 `/system/bin/swapon`
2. 系统自己的 `mmd_setup` 会在开机时抢 zram，所以必须用看门狗而不是一次性设置

---

## 14. Re-Kernel（墓碑加速）

### 14.1 它是什么

`Sakion-Team/Re-Kernel` 给「墓碑」类工具（Thanox / 黑阈 / Scene）提供内核级支持，
让被冻结的进程更快被回收、被唤醒时更快恢复。

它**不改善续航，也不影响 FCM 推送**（推送是网络唤醒路径）。

### 14.2 为什么必须 `=y`，不能出 `.ko`

| 尝试 | 结果 |
| --- | --- |
| `CONFIG_REKERNEL=m` | 上游 `LKM-Source/Kconfig` 写的是 `bool` 不是 `tristate`，`=m` 也只编成 built-in |
| 改 `tristate` + `=m` | 能出 `rekernel.ko`，但 vermagic 是 `6.6.118-android15-8-o-4k-Lvdao`，与内核 `-4k` 不符，`insmod` 报 version magic 错 |
| `CONFIG_REKERNEL=y` | ✅ 开机即有 |

### 14.3 手工集成步骤

```bash
cd /work/oneplus13
git clone https://github.com/Sakion-Team/Re-Kernel.git .patches/Re-Kernel

# 只取 LKM-Source
cp -a .patches/Re-Kernel/LKM-Source kernel_platform/common/drivers/rekernel
```

改 `kernel_platform/common/drivers/rekernel/Makefile`：

```make
# 上游是 obj-m := rekernel.o（配合 bool 也能编进去，但语义不对）
obj-$(CONFIG_REKERNEL) += rekernel.o
```

在 `drivers/Kconfig` 里挂上：

```kconfig
source "drivers/rekernel/Kconfig"
```

在 `drivers/Makefile` 里挂上：

```make
obj-$(CONFIG_REKERNEL) += rekernel/
```

配置：

```ini
CONFIG_REKERNEL=y
```

### 14.4 验证

```bash
# 离线
strings out/arch/arm64/boot/Image | grep "Thank you for choosing Re:Kernel"

# 设备上
adb shell "su -c 'grep -c rekernel /proc/kallsyms'"
# 期望：18

adb shell "su -c 'grep -E \"start_rekernel|rekernel_netlink_start\" /proc/kallsyms'"
```

> 上游 README 明确警告：装错可能开不了机。第一次建议先编一个不开
> Re-Kernel 的版本垫底，确认能开机再开。

---

## 15. 内核模块实现方式：KPM / KPN

### 15.1 区别

| 方式 | 工具 | 做什么 | 风险 |
| --- | --- | --- | --- |
| `N/A` | 无 | 不处理（默认） | 无 |
| `KPN` | `kptools` | 给编好的 Image 打 KernelPatch-Next 补丁（APatch 系） | 低（纯二进制补丁，不改源码） |
| `KPM` | `patch_linux` | 打 KernelPatch 补丁 | 中（需要源码里有对应支持） |

`build/config.sh`：

```bash
KPM_MODE="N/A"     # N/A / KPN / KPM
KPN_TOOLS_DIR=""   # 留空 = 用 patches/kpn/ 里的工具
```

### 15.2 工具放哪

脚本按这个顺序找：

1. `KPN_TOOLS_DIR` 指定的目录
2. `patches/kpn/`（仓库自带）
3. 都没有 → 报错

需要的文件：

```
patches/kpn/kptools-linux     (x86-64)
patches/kpn/kpimg-linux
patches/kpn/patch_linux
```

### 15.3 重要：门禁顺序

KPN / KPM 会改动 Image 本身，**打完补丁后 ABI 门禁的结论会失真**。
所以 `build.sh` 把门禁挪到打补丁**之前**做。

### 15.4 架构限制

`kptools` 是 x86-64 的，只能在 x86 的 WSL / Linux 上跑。
在 ARM 机器上会明确报错，不会静默失败。

### 15.5 现状

工具已放进 `patches/kpn/`，但 `KPM_MODE` 默认是 `N/A`，
**没有在真机上验证过 KPN / KPM**。想试就把 `KPM_MODE` 改成 `KPN` 再编。
