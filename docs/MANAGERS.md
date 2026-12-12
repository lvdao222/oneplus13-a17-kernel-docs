# 管理器选择与官方集成

OnePlus 13 这套内核可以分别集成 BakaSU、SukiSU Nova 或 FinaSU。**一次只编一个**，
每一套使用独立源码树，不要把三个驱动同时放进 `drivers/kernelsu`。

## 对比

| 项 | BakaSU | SukiSU Nova | FinaSU |
| --- | --- | --- | --- |
| 官方仓库 | `Baka-SU/BakaSU` | `SukiSU-Nova/SukiSU-Nova` | `LyraVoid/FinaSU` |
| 官方集成入口 | `kernel/setup.sh` | `kernel/setup.sh` + `builtin-new` | `kernel/setup.sh` + `docs/builtin-integration.md` |
| 本教程基点 | CI 同源 commit | `5a3ec414` / `builtin-new` | `v2.0.2` / `e2be5f05` |
| 驱动模式 | built-in | built-in | built-in |
| Hook / SUSFS | SUSFS inline | SUSFS inline | Tracepoint + SUSFS |
| 管理器包名 | `com.resukisu.resukisu` | `com.sukisu.nova` | `me.yuki.fina` |
| 管理器来源 | 同一次 `build-manager` CI | 官方 release | 官方 release |
| BBG | 可用 | **不可用，明确关闭** | 可用 |
| 当前验证状态 | 35307 构建 + ABI；35294 真机全项 | 开机、root、除 BBG 外功能通过 | 全项真机通过 |

## 官方集成命令

下面的命令是三个上游项目文档给出的入口。执行位置都是内核源码根目录：
`kernel_platform/common`（该目录下能看到 `drivers/`）。

### BakaSU

官方文档：<https://bakasu.org/guide/build>

```bash
cd /work/oneplus13-bakasu/kernel_platform/common

# 官方 setup：克隆 BakaSU、链接 drivers/kernelsu、修改 Makefile/Kconfig
curl -LSs "https://raw.githubusercontent.com/Baka-SU/BakaSU/main/kernel/setup.sh" | bash
```

如果需要固定到某次 CI 的驱动 commit（推荐，管理器 APK 也用同一次 CI）：

```bash
curl -LSs "https://raw.githubusercontent.com/Baka-SU/BakaSU/main/kernel/setup.sh" \
  | bash -s <head_sha>
```

### SukiSU Nova

官方文档：<https://sukisu.org/guide/how-to-integrate>

```bash
cd /work/oneplus13-sukisu/kernel_platform/common

# 官方 setup：builtin-new 分支
curl -LSs "https://git.zako.shirkneko.top:20004/shirkneko/SukiSU/raw/branch/main/kernel/setup.sh" \
  | bash -s builtin-new
```

需要复现本次结果时，再切到已验证 commit：

```bash
git -C KernelSU checkout -B builtin-new 5a3ec414
```

### FinaSU

官方文档：<https://github.com/LyraVoid/FinaSU/blob/master/docs/builtin-integration.md>

```bash
git clone https://github.com/LyraVoid/FinaSU.git /work/FinaSU
git -C /work/FinaSU checkout v2.0.2

cd /work/oneplus13-finasu/kernel_platform/common
/work/FinaSU/kernel/setup.sh --dir /work/FinaSU
```

`setup.sh` 会完成 `drivers/kernelsu` 软链和 Makefile/Kconfig 挂接。FinaSU 的
Built-In 配置还必须加 `KSU_REQUIRE_PREINIT=1`，详见
[BUILD-FINASU.md](BUILD-FINASU.md)。

## 为什么不能三套一起编

三个项目都使用同一个挂载点：

```text
drivers/kernelsu      -> 某一套管理器的 kernel/ 目录
drivers/Makefile      -> obj-$(CONFIG_KSU) += kernelsu/
drivers/Kconfig       -> source "drivers/kernelsu/Kconfig"
```

同时放进去会出现三类问题：

1. `drivers/kernelsu` 只能指向一个目录，后挂接的会覆盖前一个。
2. 三套驱动的 Kconfig 符号和 hook 实现不同，不能共用同一份 `.config`。
3. 管理器用 APK 签名识别内核，驱动源码、APK 版本和签名必须成套。

所以“多管理器支持”在教程里的含义是：**同一套源码基线，可以选择其中任意一个
管理器分别编译**，不是把三个管理器合并进同一个 `Image`。

## 源码树与耗时

推荐每个管理器一个源码树：

```text
/work/oneplus13-bakasu
/work/oneplus13-sukisu
/work/oneplus13-finasu
```

首次为某个源码树执行 `repo sync` 可能需要 20~60 分钟；同步完成后切换管理器目录
不需要再次 `repo sync`。每次改配置、换补丁或清理 `out/` 后是全量编译，机械盘上
约 9~10 分钟，SSD 会更快。这个时间和首次同步源码不是一回事。

如果确实要复用同一棵树，先撤销旧驱动：

```bash
# BakaSU / SukiSU
bash KernelSU/kernel/setup.sh --cleanup

# FinaSU
/work/FinaSU/kernel/setup.sh --cleanup
```

再挂接新管理器。不要直接覆盖 `drivers/kernelsu`。

## 验证口径

编译完成后先过 ABI 门禁，再上机。真机至少检查：

1. 能正常开机；
2. 对应管理器能识别内核（Built-In / 工作中）；
3. `su -c id` 返回 `uid=0`；
4. 公共功能：BBG（若该管理器支持）、NETFILTER、BBR3、UNICODE、HMBIRD、
   DROID SPACES；
5. SUSFS 版本和启用项；
6. lz4kd、Re-Kernel；
7. 重启后 root / SUSFS / lz4kd 仍保持；
8. 能刷回原厂 boot。
