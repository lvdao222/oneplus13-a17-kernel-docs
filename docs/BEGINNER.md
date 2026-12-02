# 小白也能看懂 —— 给 OnePlus 13 换内核是怎么回事

写给完全不懂 Linux、也不懂内核的人。全程用比喻，不要求你会编程。
看完你应该能明白：**这件事在做什么、为什么这么难、出事了怎么办**。

只想赶紧刷机的话，看 [BUILD.md](BUILD.md) 的最后一节。
想知道为什么会失败，看 [PITFALLS.md](PITFALLS.md)。

---

## 第 1 章：手机里的"内核"到底是什么

### 1.1 用一个比喻

把手机想成一辆汽车：

| 汽车 | 手机 | 说明 |
| --- | --- | --- |
| 发动机 | 内核（kernel） | 真正干活的，管所有硬件 |
| 方向盘、油门、刹车 | 系统界面（Android） | 你操作的部分 |
| 说明书 | 驱动程序 | 告诉内核怎么操作每个零件 |
| 车钥匙 | boot 分区 | 启动时第一件事就是读它 |
| 4S 店 | recovery / fastboot | 出问题时修车的地方 |

**内核是发动机**。它管着：

- CPU 什么时候跑哪个程序
- 内存怎么分配
- 屏幕怎么亮、触摸怎么响应
- WiFi 怎么连、信号怎么收发
- 电池怎么充、温度怎么控制

Android 那套界面（你平时点的图标、滑动的手势）只是"外壳"，
真正让硬件动起来的是内核。

### 1.2 为什么要换内核

原厂内核能用，但有些事它不让你做：

- 装 root（超级管理员权限）
- 用某些网络工具（比如广告拦截、流量分流）
- 跑 Linux 容器
- 调 CPU 调度策略

换一个"自己编的"内核，就能打开这些功能。代价是：

- 编错了会开不了机
- 有安全风险（解锁 bootloader 之后手机更容易被攻击）
- 可能失去保修

### 1.3 为什么"编内核"这么麻烦

因为内核和手机的**其他零件是绑死的**。

回到汽车比喻：发动机不是随便换的，新发动机的接口必须和变速箱、油管、
电路完全匹配。哪怕螺丝孔差 1 毫米都装不上。

手机内核也一样。OnePlus 13 的内核要和 **1080 个驱动模块**配合，
每个模块都记着"我要的内核长什么样"。内核稍微变一点，它们就全部罢工。

---

## 第 2 章：几个必须知道的名词

### 2.1 boot 分区

手机存储被分成很多"区"，每个区放不同的东西：

```
boot         ← 内核住在这里（我们主要改这个）
dtbo         ← 硬件描述（别碰）
vendor_boot  ← 第一阶段驱动（别碰）
vendor_dlkm  ← 厂商驱动模块（别碰）
system       ← Android 系统（别碰）
userdata     ← 你的照片、聊天记录（绝对别碰！）
```

**刷内核 = 只改 `boot` 这一个区。**

好消息：改 `boot` 不会影响 `userdata`，所以**你的数据不会丢**。
坏消息：如果改错了，手机起不来，你得想办法把 `boot` 换回去。

### 2.2 fastboot

手机的一种"维修模式"。进入方法：

1. 关机
2. 同时按住 **电源键 + 音量下键** 约 10 秒
3. 屏幕出现一只兔子和 "FASTBOOT" 字样

在这个模式下，电脑可以通过 USB 线直接读写手机的各个分区。
这是**救砖的最后一道防线**。

### 2.3 bootloader 解锁

手机出厂时 bootloader 是锁定的，只允许刷官方签名的东西。
解锁之后才能刷自己编的内核。

解锁的代价：

- 数据会被清空（第一次解锁时）
- 安全性下降
- 有些银行 App 会检测到并拒绝运行
- 可能失去保修

解锁后，`adb shell getprop ro.boot.verifiedbootstate` 会返回 `orange`。

> **⚠ 装了 SUSFS 之后这条会失灵。**
> SUSFS 的 `SPOOF_CMDLINE_OR_BOOTCONFIG` 会把它改成 `green`，
> 让你以为"怎么又上锁了"。别慌，也别跑去重新解锁（会清空数据）。
>
> 想确认真实状态，重启进 bootloader（电源+音量下），在电脑上跑：
>
> ```powershell
> .\fastboot.exe getvar unlocked
> # → unlocked: yes  就是解锁了
> ```
>
> 更简单的判断：**能刷进去就是解锁了**。SUSFS 骗的是 App，骗不了 bootloader。

### 2.4 AK3（AnyKernel3）

一个"自动换发动机的机器人"。

它是一个 zip 包，里面装着：

- 你的新内核
- 一套脚本，会自动拆开手机的 `boot` 分区、换掉内核、再装回去

好处：不用手动算偏移、不用管 AVB 签名，机器人全帮你做。

你可以：

- 用 BakaSU 管理器刷（推荐，最简单）
- 用 TWRP 刷
- 用 `adb sideload` 刷

### 2.5 CRC / ABI / vermagic

这三个词是"内核和驱动能不能配合"的技术说法。

**vermagic**：内核的"型号标签"。模块加载时会检查这个标签是否一致。
我们的内核必须标着 `6.6.118-android15-8-o-4k`，多一个字都不行。

**ABI**：Application Binary Interface，二进制接口。
说白了就是"内核和驱动的约定"——数据放在哪、函数怎么调用。

**CRC**：一种校验码。每个驱动模块里都记着"我要的内核函数应该长这样（CRC 值）"。
内核导出的 CRC 对不上，模块就拒绝加载。

**用比喻**：内核和驱动像两个拼图块。vermagic 是"拼图块上的编号"，
ABI 是"凸起和凹槽的形状"，CRC 是"形状的精确测量值"。
三者任何一个不对，就拼不上。

### 2.6 卡第一屏

刷完内核重启，手机停在 OnePlus logo 不动，一直不进系统。

**99% 的原因**：内核和驱动对不上（vermagic / CRC / ABI 不匹配）。

**怎么办**：别慌，刷回原厂 boot 就好（见第 6 章）。

---

## 第 3 章：整个流程长什么样

```
① 准备环境        在电脑上装 Linux（WSL2）
        ↓
② 下载源码        repo sync，约 20-60 分钟，几十 GB
        ↓
③ 打补丁          把别人写好的功能代码贴进源码
        ↓
④ 配置           告诉编译器"我要开哪些功能"
        ↓
⑤ 编译           把几万个源文件变成 1 个内核文件，约 40 分钟
        ↓
⑥ 门禁检查       ⚠ 关键！检查这个内核能不能用
        ↓
⑦ 打包           把内核装进 boot.img 或 AK3 zip
        ↓
⑧ 刷入           fastboot 或管理器
        ↓
⑨ 验证           开机后逐项检查功能
```

**第 ⑥ 步是分水岭**。没有这一步，你就是在赌运气。
有了这一步，刷之前就知道能不能开机。

---

## 第 4 章：为什么要装 Linux

### 4.1 不能在 Windows 上编吗

技术上可以，但非常麻烦：

- 内核编译脚本是 bash 写的，Windows 跑不了
- 工具链（clang、ld、make）是 Linux 版本的
- 大量符号链接、文件权限，Windows 文件系统不支持

所以标准做法是：**在 Windows 里装一个 Linux**。

### 4.2 WSL2 是什么

Windows Subsystem for Linux，微软官方做的"Windows 里的 Linux"。
它不是一个模拟器，是真的在跑 Linux 内核，性能接近原生。

安装只要一条命令（在管理员 PowerShell 里）：

```powershell
wsl --install -d Ubuntu-24.04
```

装完重启，就有了一个完整的 Ubuntu。

### 4.3 装完之后怎么用

在 PowerShell 里敲 `wsl` 就进去了。你会看到类似：

```
yourname@DESKTOP-XXXX:~$
```

这就是 Linux 的命令行。从这里开始，所有命令都是 Linux 命令。

想回到 Windows，敲 `exit`。

### 4.4 Windows 的文件在哪

Linux 里能看到 Windows 的盘，路径是 `/mnt/`：

```
/mnt/c/  ← C 盘
/mnt/d/  ← D 盘
```

比如 `D:\OOS\boot.img` 在 Linux 里就是 `/mnt/d/OOS/boot.img`。

**注意**：跨盘操作很慢。编译源码最好放在 Linux 自己的目录（`~/` 下面），
不要放在 `/mnt/d/`。

---

## 第 5 章：六个功能分别在干什么

这几个是本次编进去的功能。知道它们干什么，出问题时才好判断。

### 5.1 BBG（Baseband Guard，基带保护）

**干什么**：拦住恶意程序写 `modem`（基带）、`persist` 这些关键分区。

**为什么需要**：有些恶意软件会刷坏基带，导致手机永远没信号，
连刷机都救不回来（因为基带分区被写坏了）。

**怎么验证它在工作**：

```bash
adb shell su -c 'dd if=/dev/zero of=/dev/block/by-name/modem bs=4096 count=1'
# 应该被拒绝：Permission denied
```

**注意**：`BBG_BLOCK_BOOT` 必须设成 `n`，否则你连内核都刷不了。

### 5.2 NETFILTER（网络功能扩展）

**干什么**：让手机能做更复杂的网络处理。

具体包括：

- **ipset**：把几万个 IP 地址打包成一个"集合"，一条规则就能匹配
  （广告拦截、分流工具靠这个）
- **IPv6 NAT**：让 IPv6 也能做地址转换（共享网络时用）
- **TTL / HL 改写**：改数据包的"存活时间"字段
  （有些运营商靠这个判断你是不是在共享网络）

**怎么验证**：

```bash
adb shell su -c 'iptables -t mangle -A POSTROUTING -j TTL --ttl-set 64'
adb shell su -c 'ip6tables -t mangle -A POSTROUTING -j HL --hl-set 64'
adb shell su -c 'iptables -A INPUT -m set --match-set nosuchset src -j DROP'
```

前两条能成功写入就说明 TTL / HL 能用。
第三条会报 `Set nosuchset doesn't exist`——**这是好消息**，
说明内核的 ipset 匹配模块在正常工作，只是这个集合名本来就不存在。

> 注意：Android 系统默认**不带 `ipset` 这个命令行工具**。
> 内核侧已经全开了，但要在手机上敲 `ipset create ...`，
> 得自己推一个 `ipset` 二进制进去（比如从 Magisk 模块或 Termux 拿）。
> 没有这个工具不代表内核不支持。

### 5.3 CCM（拥塞控制，BBRv3）

**干什么**：控制"数据发多快"。

网络拥堵时，如果还拼命发数据，只会让情况更糟。
拥塞控制算法决定"该发多快"。

BBRv3 是目前手机上最好的算法之一，**弱网环境下提升明显**。

**怎么验证**：

```bash
adb shell su -c 'cat /proc/sys/net/ipv4/tcp_available_congestion_control'
# 应该看到：reno bbr bbr3 cubic

adb shell su -c 'sysctl -w net.ipv4.tcp_congestion_control=bbr3'
# 切换成功
```

### 5.4 UNICODE_BYPASS（不可见字符修复）

**干什么**：修一个安全漏洞。

有些恶意程序会给文件起一个"看不见的名字"（用特殊的 Unicode 字符），
这样文件管理器里看不到，但文件确实存在。杀毒软件扫不到。

这个补丁让这些字符不再被"归一化"掉，从而能被正常检测。

**这个功能你平时感知不到**，但它确实在保护你。

### 5.5 SCHED_HMBIRD（风驰调度）

**干什么**：OPLUS 自研的 CPU 调度框架。

CPU 有 8 个核心（1 超大 + 3 大 + 4 小）。什么时候用哪个核心、
跑多快、什么时候降频，这就是"调度"。

HMBIRD 让游戏场景能"按需接管"调度，跑得更流畅。

**重要**：编译进去 ≠ 立刻生效。默认 `scx_enable=0`，
由厂商的游戏优化模块在需要时打开。**这是设计行为，不是坏了**。

**怎么验证它真的能用**：

```bash
adb shell su -c 'echo 1 > /proc/hmbird_sched/scx_enable'
adb shell su -c 'dmesg | tail -3'
# 应该看到：<hmbird_sched>:hmbird enabled finished
```

### 5.6 DROID_SPACES（容器支持）

**干什么**：让你在手机上跑完整的 Linux。

不是 Termux 那种"模拟"，是真的容器——能装 Debian、Ubuntu、
跑 Docker、跑编译环境。

需要三样东西：

1. **ntsync**：Windows 程序的同步机制（跑 Wine / 游戏要用）
2. **SysV IPC**：老式进程间通信（很多 Linux 程序依赖）
3. **命名空间**：容器隔离的基础

**怎么验证**：

```bash
adb shell su -c 'ls /proc/self/ns/'
# 应该看到 10 个：
# cgroup ipc mnt net pid pid_for_children time time_for_children user uts
```

### 5.7 还有 SUSFS 和 BakaSU

**BakaSU**：root 管理器。给你超级管理员权限。

**SUSFS**：隐藏 root 痕迹。让银行 App、游戏反作弊检测不到你 root 了。

这两个是配套的，建议一直开着。

### 5.8 管理器 App 和内核必须"穿同一双鞋"

这是最容易搞错、也最容易被老教程带偏的一点。

管理器 App 和内核驱动是两个东西：

- **内核驱动**：编进内核里，负责真正干活
- **管理器 App**：装在手机上的那个图标，负责给你看界面、点按钮

它们**必须来自同一个版本**。为什么？

因为两边都会算一个版本号，公式一模一样：

```
版本号 = 30700 + 这个仓库一共有多少次提交
```

举例：BakaSU 仓库现在有 4594 次提交 → 版本号 = 30700 + 4594 = **35294**。

如果内核用的是最新代码（35294），而你装的 App 是三个月前下载的（35257），
管理器首页就会出现一行黄色警告，说"内核版本不匹配"。

> 这个数字**每天都在涨**（作者每提交一次代码就 +1），所以别背数字，
> 记住公式就行。你现在这台机器上跑的是 **35294**。

**怎么保证一致？** 不要分别去"下载最新内核"和"下载最新 App"。正确做法是：

> 找到 BakaSU 在 GitHub 上**最近一次编译成功的记录**，
> 用这次记录里的代码编内核，用这次记录里的 App 装手机。

一次记录 = 一对配套的内核和 App。`build/build.sh` 会自动这么干，
而且如果这次代码编不过，会自动往回退到上一次成功的记录。

### 5.9 "整活"：改显示的名字

管理器首页有几行字，可以改成你自己喜欢的：

```
内核版本    v4.2.0-rc3-6a9851e0      ← 这个能改
管理器版本  v4.2.0-rc3 (35294/13)    ← 这个要重打包 App 才能改
```

改「内核版本」很简单，在 `config.sh` 里改一行：

```bash
KSU_FULL_NAME_FORMAT="OP13-%TAG_NAME%-%KSU_VERSION%"
```

编译出来就显示 `OP13-v4.2.0-rc3-35294`。

改「管理器版本」要动 App 本身，风险高一些，`config.sh` 里也有开关：

```bash
MANAGER_VERSION_OVERRIDE="Lvdao"
```

⚠ 改 App 必须重新签名，签名的东西一变，内核就不认这个 App 了。
脚本会自动把新签名也编进内核，但**装之前必须先把旧管理器卸载掉**。
如果你只是想让手机看起来"是我的内核"，改第一行就够了，别动第二行。

---

## 第 6 章：出事了怎么办

### 6.1 最重要的原则

**只要 fastboot 还能进，手机就一定能救回来。**

所以刷之前，先确认你能进 fastboot：

1. 关机
2. 按住 **电源 + 音量下** 10 秒
3. 看到兔子和 FASTBOOT 字样

能进就放心刷。

### 6.2 卡第一屏

**症状**：重启后停在 OnePlus logo，超过 5 分钟不动。

**处理**：

1. 长按 **电源 + 音量下** 10 秒，强制重启
2. 松手后立刻再按住 **电源 + 音量下**，进 fastboot
3. 电脑上执行：

```powershell
cd C:\Users\<你>\platform-tools
.\fastboot.exe devices          # 确认能看到设备
.\fastboot.exe flash boot D:\OOS\17.0.0.102\images\boot.img
.\fastboot.exe reboot
```

刷回原厂 boot，数据不会丢，手机会正常开机。

> **⚠ 千万别刷错文件。**
>
> 你电脑上可能有好几个 `boot*.img`，名字都差不多。有个特别坑的情况：
> 你之前备份的那个叫 `boot_backup_stock.img` 的文件，**其实不是原厂**——
> 它是你当时手机上跑着的那个自编内核。拿它救砖，等于又刷了一遍坏内核。
>
> 怎么分辨？把文件拖进下面这条命令（PowerShell）：
>
> ```powershell
> $t=[Text.Encoding]::GetEncoding(28591).GetString([IO.File]::ReadAllBytes('D:\你的文件.img'))
> [regex]::Match($t,'Linux version 6\.6\.\d+\S*\s+\([^\)]{1,40}\)').Value
> ```
>
> - 看到 `kleaf@build-host` → **真原厂**，可以救砖
> - 看到 `builder@builder` → **自己编的**，刷了没用
>
> 最保险的原厂 boot 永远在固件包里：`D:\OOS\17.0.0.102\images\boot.img`。

### 6.3 进不了 fastboot

**先试这两组按键**（各按住 15 秒）：

- 电源 + 音量下 → fastboot
- 电源 + 音量上 → recovery

都不行的话，试试：

1. 插上充电器，等 10 分钟（可能只是没电了）
2. 换一根数据线（有些线只能充电不能传数据）
3. 换个 USB 口（优先用 USB 2.0 口）

### 6.4 最坏情况：连 fastboot 都进不去

用官方的 **MSM Download Tool**（一加/OPPO 的救砖工具），
或者用官方全量包恢复。

**这条路会清空数据**，但能把手机救活。

**绝对不要在这种情况下重新锁 bootloader。**
锁了之后连 MSM 都救不回来。

### 6.5 能开机但功能不对

比如：root 不工作、某个功能用不了。

**先别急着重刷**，按顺序查：

```bash
# 1. 内核版本对不对
adb shell uname -r
# 应该是 6.6.118-android15-8-o-4k

# 2. root 有没有
adb shell su -c id
# 应该是 uid=0(root)

# 3. 内核日志里有没有报错
adb shell su -c 'dmesg | grep -iE "error|fail" | head -20'
```

- 版本不对 → 刷错了包
- root 没有 → 内核里没编进 BakaSU
- dmesg 一堆 `disagrees about version of symbol` → ABI 不对，重编

### 6.6 想彻底恢复原样

1. 刷回原厂 boot（见 6.2）
2. 卸载 BakaSU 管理器
3. 如果想重新锁 bootloader：`fastboot oem lock`

锁 bootloader 会清空数据。而且如果内核不是原厂的，锁了会开不了机。
**确认刷回原厂 boot 之后再锁。**

---

## 第 7 章：常见疑问

### Q：刷内核会丢数据吗

**不会**。刷的只是 `boot` 分区，你的照片、聊天记录在 `userdata` 分区，
完全不受影响。

但**解锁 bootloader 会清空数据**（第一次解锁时）。

### Q：能刷回去吗

能。刷原厂 boot 就回去了，一分钟的事。

### Q：会不会变砖

只要 fastboot 能进，就不会真砖。最坏情况用 MSM 工具恢复。

### Q：多久能弄完

- 第一次装环境 + 下源码：2~3 小时（主要是下载慢）
- 之后每次编译：40 分钟左右（机械盘）或 15 分钟（SSD）
- 刷机：3 分钟

### Q：一定要用 Linux 吗

编译必须。刷机不需要（Windows 就行）。

### Q：为什么别人编的能直接用，我要自己编

因为内核和**具体的固件版本**绑定。别人的内核是给 `16.0.9.401` 编的，
你的是 `17.0.0.102`，驱动模块不一样，直接刷会卡第一屏。

### Q：能不能不改内核，只装 root

可以，用 Magisk 或 KernelSU 的"boot 补丁"方式。但那只能 root，
拿不到本文说的六个功能（BBG、ipset、BBRv3 等都需要改内核）。

### Q：编一次要多少磁盘

源码 + 产物约 60~80 GB。SSD 上会快很多。

### Q：我的电脑配置够吗

最低：4 核 CPU、8 GB 内存、100 GB 空闲磁盘。
推荐：8 核以上、16 GB 内存、SSD。

内存不够会 OOM（编译到一半被杀）。可以调低并发（`-j4`）。

### Q：编译时电脑能正常用吗

能，但会卡。`-j6` 会占满 6 个核心。建议睡前挂着编。

### Q：日志里一堆 WARNING 是不是坏了

大概率不是。看 [PITFALLS.md](PITFALLS.md) 第四部分，
里面列了几个"看着像错误其实是正常"的日志。

判断标准很简单：

- `WARNING:` → 诊断信息，继续跑
- `Unable to handle kernel` / `Kernel panic` → 真故障

### Q：怎么知道编出来的内核是好的

三步：

1. 版本串对：`strings Image | grep 6.6.118` 只有一个干净的结果
2. 门禁 PASS：`abi-gate.sh` 输出 `PASS`（脚本在 BUILD.md 附录 B）
3. 刷完能开机、`uname -r` 对、`su` 能用

---

## 第 8 章：术语速查表

| 词 | 一句话解释 |
| --- | --- |
| 内核 / kernel | 管硬件的那层软件，手机的"发动机" |
| 驱动 / module / .ko | 让内核认识某个硬件的"说明书" |
| boot 分区 | 内核住的地方 |
| fastboot | 手机的维修模式，能直接读写分区 |
| recovery | 另一个维修模式，能刷 zip 包 |
| bootloader | 开机第一段程序，决定能不能刷机 |
| 解锁 | 放开 bootloader 的限制，允许刷第三方 |
| root | 超级管理员权限 |
| AK3 | 自动换内核的 zip 包 |
| ABI | 内核和驱动的二进制约定 |
| CRC | 校验码，用来确认"约定"没变 |
| vermagic | 内核的型号标签 |
| KMI | Kernel Module Interface，内核模块接口的版本 |
| GKI | Google 定义的通用内核，厂商在此基础上改 |
| defconfig | 内核的"功能开关清单" |
| 编译 / build | 把源代码变成可执行文件 |
| 门禁 / gate | 刷之前的自动检查，防止刷坏 |
| 卡第一屏 | 开机停在 logo，进不了系统 |
| 砖 | 手机完全不能用（真砖很少见） |
| MSM | 官方的救砖工具，能恢复任何状态 |

---

## 第 9 章：下一步做什么

1. **先读 [BUILD.md](BUILD.md) 的第 1 章**，把环境装好
2. **按 BUILD.md 一步步走**，不要跳步
3. **编完一定要跑门禁**，PASS 了再刷
4. **刷之前备份**：至少确认 `stock_boot.img` 在手上
5. **第一次刷用 fastboot**，比管理器直观，出问题好判断
6. **刷完逐项验证**，别只看"能开机"就完事

遇到问题先看 [PITFALLS.md](PITFALLS.md) 的第六部分表格，
26 个坑基本覆盖了你会遇到的所有情况。

---

## 附：一句话总结

**内核是手机的发动机，换发动机要和 1080 个零件对上接口。
对不上就卡第一屏，但刷回原厂 boot 就能恢复。
所以核心工作是：确保接口对得上——这就是"门禁"的意义。**

---

## 第 10 章：让内存"更耐挤"——ZRAM 换成 lz4kd

### 10.1 先说 ZRAM 是什么

手机内存（RAM）不够用的时候，系统会把一些"暂时不用"的东西
**压缩**后塞进内存里的一小块区域，腾出地方给正在用的 App。

这块"压缩区"就叫 **ZRAM**（可以理解成"内存里的压缩背包"）。

压缩得越狠，同样 8.5 GB 的背包能塞进更多东西 —— 但压缩本身也要花 CPU。
所以要找一个**又省地方、又不太费 CPU** 的压缩算法。

### 10.2 为什么大家都想要 lz4kd

| 算法 | 压缩率 | 速度 | 说明 |
| --- | --- | --- | --- |
| `lzo-rle` | 一般 | 快 | 一加原厂默认 |
| `lz4` | 一般 | 很快 | 通用 |
| `lz4k` | 好一点 | 快 | 国产优化版 |
| **`lz4kd`** | **最好** | 还行 | 在 lz4k 基础上再优化，OPLUS 系常用 |

`lz4kd` 能把更多东西塞进同样的空间，相当于**白送你一点内存**。

### 10.3 这里有个大坑：一加 13 的 ZRAM 不是"普通 ZRAM"

网上大多数教程会说："编一个 `zram.ko`，刷进去就能换算法。"

**这句话在一加 13 上是错的。**

一加 13 的 ZRAM 是 OPPO/一加自己写的一个模块
（`oplus_bsp_hybridswap_zram.ko`）做的，不是 Linux 通用的那个 `zram.ko`。
通用的那个文件虽然躺在系统里，但**开机时根本没被加载**。

打个比方：

> 你以为手机的"压缩背包"是标准款，买个标准配件就能换。
> 结果拆开发现是一加自己焊死的定制款，标准配件插不进去。

**正确做法**：不换背包，只换"压缩方式"。
把 `lz4kd` 这个算法**直接编进内核本体**，开机时它就在那儿了。
然后跟系统说一句"用 lz4kd 压"，就完事了。

### 10.4 编译时怎么开

在 `build/config.sh` 里：

```bash
FEAT_ZRAM_LZ4KD=1      # 打开 lz4kd
```

或者用向导：

```bash
bash build/wizard.sh
# 第 4 步问 "LZ4KD（推荐）" 时按回车（默认就是开）
```

编完之后，`build.sh` 会**自动**多生成一个文件：

```
out/ZRAM_lz4kd_<时间>.zip
```

这个小 zip 里**没有任何 .ko**，只有几个开机脚本。
它的作用就一句话：**开机后把 zram0 的压缩算法切成 lz4kd。**

### 10.5 怎么装

和装普通 KernelSU 模块一样：

1. 打开管理器（BakaSU）
2. 模块 → 从本地安装
3. 选 `ZRAM_lz4kd_<时间>.zip`
4. 重启

或者用命令行：

```bash
adb push out/ZRAM_lz4kd_20261203-lz4kd5.zip /data/local/tmp/zram.zip
adb shell "su -c 'ksud module install /data/local/tmp/zram.zip'"
adb reboot
```

### 10.6 怎么知道成功了

重启后等 1 分钟（模块要等系统启动完才动手），然后：

```bash
adb shell "su -c 'cat /sys/block/zram0/comp_algorithm'"
```

看到**方括号**括住 `lz4kd` 就对了：

```
lzo lzo-rle lz4 zstd lz4k zstdn zstdn_o [lz4kd]
                                              ↑ 这个方括号 = 正在用
```

再确认 swap 挂上了：

```bash
adb shell "su -c 'cat /proc/swaps'"
# 应该有 /dev/block/zram0 这一行
```

还有一个日志，出问题时先看它：

```bash
adb shell "su -c 'cat /data/local/tmp/zram-algo.log'"
```

正常的话最后两行是：

```
... 完成：lz4kd / 9126805504
... 稳定，退出
```

### 10.7 为什么它要"盯 3 分钟"

你可能觉得：切个算法，一句话的事，为什么要盯 3 分钟？

因为**开机的时候，系统自己也在动这块地方**。

开机顺序大概是：

```
内核启动 → 系统启动 → mmd_setup 设置 zram → 我们的模块才被允许跑
```

如果我们的模块跑得太早，系统后面会把设置**覆盖回去**。
表现就是：算法对了，但 swap 没挂上；或者过一会儿算法又变回 `lzo-rle`。

所以这个模块的做法是：

1. 等系统说"我启动完了"（`sys.boot_completed=1`）
2. 再等 10 秒，让系统把手上的活干完
3. 然后**每 5 秒检查一次**，不对就修，连续 5 次都对才收工

这叫"看门狗"（watchdog）—— 像一条狗守在门口，看到不对就叫。

### 10.8 想换别的算法 / 改容量

模块装好后，`/data/adb/modules/zram-algo-lz4kd/config.prop` 可以改：

```properties
ZRAM_ALGO=lz4kd          # 换成 lz4k / lz4 / zstd 也行（内核里得先编进去）
ZRAM_SIZE=9126805504     # 8.5G，原厂值
ZRAM_PRIORITY=100
```

改完重启，或者管理器里点模块的「执行」按钮立刻生效。

> ⚠ `ZRAM_PRIORITY` 必须是 0~32767。填负数会报
> `swapon: -p < 0`，swap 挂不上。

### 10.9 不想要了怎么办

管理器里把 `ZRAM 算法切换（lz4kd）` 这个模块**关掉或删掉**，重启。

系统会回到原厂默认（`lzo-rle`）。内核里的 lz4kd 还在，只是没人用它了，
不影响任何东西。

### 10.10 一句话记住

> **lz4kd 是编进内核的"压缩方式"，那个 zip 只是开机时跟系统说一句
> "用 lz4kd 压"。两者缺一不可：没编进去，说了也没用；没装 zip，
> 编了也不会自动用。**
