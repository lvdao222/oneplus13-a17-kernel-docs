# 功能说明 —— OnePlus 13 自定义内核

这份文档只讲**多了什么功能、对你有什么用、怎么确认**。
编译、刷机、回滚看 [BUILD.md](BUILD.md) 和三个管理器的分步教程。

---

## 1. 先选管理器

| 管理器 | 包名 | 特点 | 本内核状态 |
| --- | --- | --- | --- |
| BakaSU | `com.resukisu.resukisu` | 老牌，SUSFS inline，支持多管理器 | 35294 六项通过；35307 构建通过待复验 |
| SukiSU Nova | `com.sukisu.nova` | 新 UI，SUSFS inline | 除 BBG 外功能通过；**BBG 明确关闭** |
| FinaSU | `me.yuki.fina` | Tracepoint + SUSFS，动态管理器 | **全项通过（含 BBG）** |

SukiSU 关闭 BBG 不是编译失败，是它的 `file_permission` LSM hook 替换会绕过
BBG。需要 BBG 就用 BakaSU / FinaSU。

---

## 2. 功能清单

### 2.1 BBG（基带保护）

- **作用**：阻止非授权进程写 `modem`、`boot`、`recovery` 等关键分区。
- **你能感觉到**：恶意脚本/模块想格式化基带时会被拒绝；日常使用无感。
- **确认**：`/sys/kernel/security/lsm` 含 `baseband_guard`；写保护分区返回
  `Operation not permitted`，`dmesg` 有 `baseband_guard: deny`。
- **注意**：`BBG_BLOCK_BOOT` / `BBG_BLOCK_RECOVERY` 必须关闭，否则管理器
  自己也刷不了内核。SukiSU 不启用。

### 2.2 NETFILTER（网络扩展）

- **作用**：ipset、IPv6 NAT、TTL / HL 修改。
- **用途**：代理分流、热点共享、游戏加速、部分网络工具。
- **确认**：`ipset` 可用；`ip6tables -t nat -A POSTROUTING -j MASQUERADE`、
  `TTL --ttl-set`、`HL --hl-set` 都能成功。

### 2.3 BBRv3（拥塞控制）

- **作用**：在高延迟/丢包网络下提高吞吐、降低排队。
- **确认**：`sysctl net.ipv4.tcp_available_congestion_control` 里有 `bbr3`，
  可切到 `bbr3`。

### 2.4 Unicode 绕过修复

- **作用**：修复不可见字符文件名绕过检测的问题。
- **用途**：安全性和文件系统兼容性；没有日常开关。
- **确认**：`CONFIG_UNICODE=y`，补丁已应用。

### 2.5 HMBIRD（风驰调度）

- **作用**：OPLUS 的性能调度框架，重载/游戏时响应更快。
- **确认**：`/proc/hmbird_sched/` 存在；`echo 1 > scx_enable` 后 `dmesg`
  出现 `hmbird enabled finished`。

### 2.6 DROID SPACES（容器支持）

- **作用**：ntsync + SysV IPC + 命名空间。
- **用途**：容器、模拟器、Wine/Box64 类工具。
- **确认**：`/dev/ntsync` 存在；`/proc/self/ns/` 有 10 个命名空间。

### 2.7 SUSFS（隐藏 root 痕迹）

- **作用**：向检测 root 的 App 隐藏 su、模块、挂载痕迹。
- **版本**：v2.4.0。
- **差异**：BakaSU / SukiSU 是 inline；FinaSU 是 Tracepoint + SUSFS。
- **确认**：`susfs show version` → `v2.4.0`；`show enabled_features` 列出
  SUS_PATH / SUS_MOUNT / SUS_KSTAT / SUS_MAP / OPEN_REDIRECT 等。

### 2.8 ZRAM lz4kd（内存压缩）

- **作用**：同样的物理内存装下更多后台，减少杀进程。
- **容量**：8.5 GiB（`9126805504`），开机由模块自动切换。
- **确认**：`cat /sys/block/zram0/comp_algorithm` 里 `[lz4kd]`。
- **注意**：模块被 disable、或容量配置写错，会退回 `[lz4]`。

### 2.9 Re-Kernel（墓碑加速）

- **作用**：加速后台回收后的冷启动，减少“杀后台再打开”的等待。
- **确认**：`grep -c rekernel /proc/kallsyms` → `18`。

### 2.10 KPM / KPN

- **状态**：默认关闭。
- 本教程不涉及 KPM / KPN 的具体操作；普通使用不需要。

---

## 3. 三套管理器功能对照

| 功能 | BakaSU | SukiSU Nova | FinaSU |
| --- | --- | --- | --- |
| BBG | ✅ | ❌（教程关闭） | ✅ |
| NETFILTER | ✅ | ✅ | ✅ |
| BBRv3 | ✅ | ✅ | ✅ |
| Unicode 修复 | ✅ | ✅ | ✅ |
| HMBIRD | ✅ | ✅ | ✅ |
| DROID SPACES | ✅ | ✅ | ✅ |
| SUSFS | ✅ inline | ✅ inline | ✅ Tracepoint |
| ZRAM lz4kd | ✅ | ✅ | ✅ |
| Re-Kernel | ✅ | ✅ | ✅ |

---

## 4. 一分钟自检

```bash
adb shell "su -c id"                                   # uid=0，u:r:ksu:s0
adb shell "su -c 'cat /proc/version'"                  # 6.6.118-android15-8-o-4k
adb shell "su -c 'grep -c rekernel /proc/kallsyms'"    # 18
adb shell "su -c 'cat /sys/block/zram0/comp_algorithm'" # [lz4kd]
adb shell "su -c '/data/adb/ksu/bin/susfs show version'" # v2.4.0
adb shell "su -c 'sysctl net.ipv4.tcp_available_congestion_control'" # 含 bbr3
```

更完整的验收命令见 [BUILD.md 第 10 章](BUILD.md#10-刷入与回滚)。

---

## 5. 相关文档

- [BUILD.md](BUILD.md) —— 编译、刷机、验收总入口
- [BUILD-BAKASU.md](BUILD-BAKASU.md)
- [BUILD-SUKISU.md](BUILD-SUKISU.md)
- [BUILD-FINASU.md](BUILD-FINASU.md)
- [PITFALLS.md](PITFALLS.md) —— 踩坑记录
