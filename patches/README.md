# 补丁与配置片段

这些文件是构建本内核时实际使用的补丁。**按 BUILD.md 的顺序应用**。

## 目录

| 文件 | 作用 | 来源 / 许可 |
| --- | --- | --- |
| `50_add_susfs_in_gki-android15-6.6.patch` | SUSFS 主补丁（**v2.4.0**，3422 行） | [simonpunk/susfs4ksu](https://gitlab.com/simonpunk/susfs4ksu)，GPL-2.0 |
| `susfs4ksu/` | SUSFS 新增源文件（不在 patch 内） | 同上 |
| `fengchi_oneplus_13_b.patch` | 风驰 / HMBIRD 调度 | 由 OnePlusOSS 公开内核源码导出，GPL-2.0 |
| `unicode_6.1+.patch` | Unicode 不可见字符绕过修复 | 针对 Linux `fs/unicode`，GPL-2.0 |
| `0001-net-tcp-backport-BBRv3-to-android15-6.6.patch` | BBRv3 拥塞控制 | 上游 BBRv3 回移，GPL-2.0 |
| `ntsync_base.patch` | ntsync 驱动主体 | 上游 Linux ntsync（Elizabeth Figura），GPL-2.0 |
| `ntsync_compat_android15-6.6.patch` | ntsync 挂进 Kconfig/Makefile | 同上 |
| `ghost-task-for-midas.patch` | 防 `oplus_bsp_midas` 空指针 | 本项目，GPL-2.0 |
| `config/*.cfg` | 7 个配置片段 | 本项目，GPL-3.0 |

## 顺序

```text
1. SUSFS 主补丁 + 复制 susfs4ksu/
2. fengchi（HMBIRD）
3. unicode
4. BBRv3
5. ntsync 主体 + 兼容层
6. ghost task
7. 然后合并 config/*.cfg
```

顺序不能乱：`fengchi` 会改 `gki_defconfig`（删 `SLIM_SCHED`、加 `HMBIRD_SCHED`），
如果先合并 config 再打这个补丁，配置会被覆盖。

## 补丁之外的必改项

这几个改动**不在任何 patch 里**，必须手工做（BUILD.md 第 5 节有完整说明）：

1. `scripts/setlocalversion` 最后一行改成 `echo "6.6.118-android15-8-o-4k"`
2. `include/linux/sched.h` 里 SysV IPC 用 KABI 槽位 6/7/8
3. `drivers/Makefile` + `drivers/Kconfig` 挂 `kernelsu`
4. `security/Makefile` + `security/Kconfig` 挂 `baseband-guard`
   - `security/baseband-guard` 必须是**整个目录**的软链（`ln -s ../Baseband-guard`），
     只链 `Makefile`/`Kconfig` 会报
     `No rule to make target 'security/baseband-guard/baseband_guard.o'`
5. `fs/susfs.c` 两个函数加 `__maybe_unused` —— **仅 v2.3.x 及更早需要，v2.4.0 已不需要**

## 说明

- 补丁里的邮箱、签名都是**上游内核作者**的，与本项目无关。
- `fengchi` 那份是从 OnePlusOSS 公开仓库导出的，不含任何私有代码。
- 应用前建议先 `patch --dry-run`，确认没有 reject 再正式打。

## SUSFS 版本策略

这里放的是**快照**（v2.4.0，commit `27dd26e1`），用于离线复现和"上游最新打不上"时兜底。

实际构建时的默认行为是**拉上游最新**：

```text
git clone -b gki-android15-6.6 https://gitlab.com/simonpunk/susfs4ksu.git
  ├─ 试打补丁 → 成功就用它
  ├─ 失败 → git checkout HEAD~1 再试（最多 3 次）
  └─ 全都失败 → 才用这里的快照
```

想钉死某个版本，设 `SUSFS_COMMIT`；想强制用快照，设 `SUSFS_SOURCE="pinned"`。
