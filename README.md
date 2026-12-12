# OnePlus 13（CPH2653 / sun / SM8750）Android 17 内核编译教程

这是一份**手工编译教程**，不是一键脚本仓库。目标是从 OnePlusOSS 公开源码和
BakaSU / SukiSU Nova / FinaSU 官方集成方式出发，任选一个管理器完成：

```text
环境 → 拉源码 → 挂接管理器 → 打公共补丁 → 生成配置 → 编译
     → ABI 门禁 → 打包 boot.img / AK3 → 刷入 → 真机验收
```

教程内容只包含文档、公开补丁和配置片段。文中命令全部使用 `repo`、`git`、`patch`、
`make`、`fastboot` 等通用工具，不依赖任何本地构建器或刷机器。

## 设备与基线

| 项 | 值 |
| --- | --- |
| 设备 | OnePlus 13，`CPH2653`，代号 `sun`，SoC `SM8750` |
| 固件 | `CPH2653_17.0.0.102(EX01)`，Android 17 |
| 内核版本串 | `6.6.118-android15-8-o-4k` |
| KMI | generation 8（`android15-8`） |
| 源码 | `OnePlusOSS/kernel_manifest`，`oneplus/sm8750`，`oneplus_13_b.xml` |

> OnePlusOSS 目前没有 `sm8750_b_17.0.0_*` 公共分支。Android 17 仍然使用
> 6.6.118 / android15-6.6 / KMI 8 的源码基线，配置基线则来自原厂 Android 17
> `boot.img` 内嵌的 config。

## 先选一个管理器

**一次只编一个管理器。** 三套驱动都会占用内核树里的 `drivers/kernelsu`，不要
把 BakaSU、SukiSU、FinaSU 同时塞进同一棵树。

| 管理器 | 官方集成 | Hook / SUSFS | 管理器包名 | 状态 |
| --- | --- | --- | --- | --- |
| BakaSU | `Baka-SU/BakaSU`，官方 `kernel/setup.sh` | SUSFS inline | `com.resukisu.resukisu` | 35294 真机通过；35307 构建 + ABI 通过 |
| SukiSU Nova | `SukiSU-Nova/SukiSU-Nova`，官方 `kernel/setup.sh` + `builtin-new` | SUSFS inline | `com.sukisu.nova` | 2026-12-12 开机/root/功能通过；**BBG 关闭** |
| FinaSU | `LyraVoid/FinaSU`，官方 `kernel/setup.sh` + `docs/builtin-integration.md` | Tracepoint + SUSFS | `me.yuki.fina` | 2026-12-12 全项真机通过（含 BBG） |

详细对比、官方入口和选择建议见 [docs/MANAGERS.md](docs/MANAGERS.md)。

SukiSU 的 BBG 不是编译失败，而是它的 `file_permission` LSM hook 替换会绕过后面的
BBG hook。需要 BBG 请选 BakaSU 或 FinaSU；SukiSU 教程明确关闭 BBG。

## 文档

| 文档 | 内容 |
| --- | --- |
| [docs/BEGINNER.md](docs/BEGINNER.md) | 功能说明：多了什么、有什么用、怎么确认 |
| [docs/MANAGERS.md](docs/MANAGERS.md) | 三套管理器的官方来源、集成方式、能力与验证状态 |
| [docs/BUILD.md](docs/BUILD.md) | 公共手工流程：环境、源码、公共补丁、配置、编译、ABI、打包、刷机 |
| [docs/BUILD-BAKASU.md](docs/BUILD-BAKASU.md) | BakaSU 专用步骤 |
| [docs/BUILD-SUKISU.md](docs/BUILD-SUKISU.md) | SukiSU Nova 专用步骤 |
| [docs/BUILD-FINASU.md](docs/BUILD-FINASU.md) | FinaSU 专用步骤 |
| [docs/PITFALLS.md](docs/PITFALLS.md) | 历史踩坑记录：现象、根因、规避方法 |

## 编译路线

1. 按 [docs/BUILD.md](docs/BUILD.md) 第 1 章安装 WSL2 / Linux 编译环境。
2. 为选中的管理器准备**独立源码树**，例如：

   ```text
   /work/oneplus13-bakasu
   /work/oneplus13-sukisu
   /work/oneplus13-finasu
   ```

3. 按对应管理器教程完成驱动挂接和专用配置。
4. 回到 [docs/BUILD.md](docs/BUILD.md) 第 4~10 章打公共补丁、生成配置、编译、
   跑 ABI 门禁、打包和刷机。
5. 按 [docs/BEGINNER.md](docs/BEGINNER.md) 的“一分钟自检”验收。

### 切换管理器要不要重新等 30 分钟？

不需要重新 `repo sync`，前提是每个管理器使用独立源码树。首次为某个源码树同步
源码时，`repo sync` 可能需要 20~60 分钟；之后切换目录直接编译即可。改配置、
换补丁或清掉 `out/` 后是**全量编译**，在这台机器的机械盘上约 9~10 分钟，
不是首次同步的 30 分钟。

如果复用同一棵树，必须先用管理器官方 `setup.sh --cleanup` 撤销旧驱动，再挂接
新驱动；不要在同一棵树里覆盖 `drivers/kernelsu`。

## 已验证结果

| 管理器 | 驱动 / 管理器 | 结果 |
| --- | --- | --- |
| BakaSU | `dca70aef` / 35307；35294 已上机 | 35307 构建与 ABI 1082/1082 通过；35294 六项功能真机通过 |
| SukiSU Nova | `5a3ec414` / `com.sukisu.nova` v3.0.0（UAPI 6） | 开机、root、SUSFS v2.4.0 inline、lz4kd、Re-Kernel、NETFILTER/BBR3/HMBIRD/DROID SPACES 通过；BBG 不启用 |
| FinaSU | `e2be5f05` / `me.yuki.fina` v2.0.2（33394-7） | 开机、root、六项功能、SUSFS v2.4.0、lz4kd、Re-Kernel、重启保持、ABI 1082/1082 全部通过 |

以上是这台 OnePlus 13 的实测结果，不代表其他机型或其他固件版本。

## 公共功能

公共补丁和配置片段在 [`patches/`](patches/)：

| 内容 | 位置 |
| --- | --- |
| 功能补丁 | `patches/*.patch` |
| SUSFS v2.4.0 源文件 | `patches/susfs4ksu/` |
| 公共配置片段 | `patches/config/*.cfg` |
| 管理器专用配置 | `patches/managers/<manager>/config.cfg` |

补丁来源、顺序和许可见 [patches/README.md](patches/README.md)。管理器教程只负责
说明“选哪个 commit、用哪个官方 setup、改哪些 KSU/SUSFS 配置”，公共步骤不重复。

## 免责声明

- 仅针对 **OnePlus 13 `CPH2653` / `sun` / `SM8750` / `CPH2653_17.0.0.102`**。
- 刷内核需要解锁 bootloader，会失去保修，并可能影响银行/支付类 App。
- 刷机有风险。刷前保留原厂 `boot.img`，并确认设备能进 fastboot。
- 固件大版本升级后必须重新提取 config、重编内核，不能直接沿用旧镜像。
- 本项目与 OnePlus、OPPO、KernelSU、BakaSU、SukiSU、FinaSU 官方均无关联。

## 许可

本仓库的文档与配置片段以 [GPL-3.0](LICENSE) 发布。

内核源码来自 OnePlusOSS，遵循其原有许可（GPL-2.0）。文中引用的第三方项目：

| 项目 | 许可 |
| --- | --- |
| Linux kernel | GPL-2.0 |
| KernelSU / BakaSU / SukiSU / FinaSU | GPL-2.0 |
| SUSFS (susfs4ksu) | GPL-2.0 |
| Baseband-guard | GPL-2.0 |
| AnyKernel3 | 见其自带 LICENSE |

文档中的设备标识（序列号、IMEI 等）均已移除。

## 致谢

- [OnePlusOSS](https://github.com/OnePlusOSS) —— 公开内核源码
- [Baka-SU/BakaSU](https://github.com/Baka-SU/BakaSU) —— BakaSU
- [SukiSU-Nova/SukiSU-Nova](https://github.com/SukiSU-Nova/SukiSU-Nova) —— SukiSU Nova
- [LyraVoid/FinaSU](https://github.com/LyraVoid/FinaSU) —— FinaSU
- [simonpunk/susfs4ksu](https://gitlab.com/simonpunk/susfs4ksu) —— SUSFS
- [vc-teahouse/Baseband-guard](https://github.com/vc-teahouse/Baseband-guard) —— BBG
- [osm0sis/AnyKernel3](https://github.com/osm0sis/AnyKernel3) —— 刷机脚本框架
