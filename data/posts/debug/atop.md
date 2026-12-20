# Ubuntu 24.04 LTS：Atop + netatop-bpf 安装与使用指南

> 更新：2026-12-18。适用标准 Ubuntu 24.04 官方 Linux 内核（GA 6.8 或兼容 HWE 内核）。不针对 WSL2 或厂商定制的 5.10 内核。

## 1. 功能与架构

Atop 采集 CPU、内存、磁盘 I/O 等资源，并负责实时展示和历史记录；netatop-bpf 使用 eBPF 统计进程 TCP/UDP socket 流量，通过 Unix Domain Socket 向 Atop 提供数据。

```mermaid
flowchart TD
    A[procfs / sysfs / taskstats] --> D[Atop]
    B[TCP / UDP tracepoint] --> C[eBPF Map]
    C --> E[netatop 后台进程]
    E -->|Unix Domain Socket| D
    D --> F[实时界面]
    D --> G[历史日志]
    D --> H[结构化输出]
```

| 功能 | 数据来源 |
|---|---|
| 进程 CPU、内存、磁盘 I/O | Atop |
| 进程 TCP/UDP 网络统计 | netatop-bpf |
| 历史记录及回放 | Atop |

## 2. Step 1：检查系统及内核

```bash
cat /etc/os-release
uname -r
uname -m
ls -lh /sys/kernel/btf/vmlinux

grep -E '^CONFIG_(BPF|BPF_SYSCALL|BPF_JIT|BPF_EVENTS|DEBUG_INFO_BTF|FTRACE)=' \
    /boot/config-$(uname -r)
```

项目要求内核 >= 6.3、Clang >= 11；Ubuntu 24.04 默认 GA 内核为 6.8，仍须以实际运行内核及功能检查为准。上述配置通常应为 `y`。

```bash
mountpoint -q /sys/kernel/tracing || \
    sudo mount -t tracefs tracefs /sys/kernel/tracing

sudo grep -E '^sock:sock_(send|recv)_length$' \
    /sys/kernel/tracing/available_events
```

预期结果（顺序可能不同）：

```text
sock:sock_send_length
sock:sock_recv_length
```

**注意：** 项目 README 中的 `sock_sendmsg_length` / `sock_recvmsg_length` 与实际源码使用的名称不同。以实际 BPF 源码及内核事件列表为准。如果两个事件不存在，先排查内核，不要盲目编译或修改 tracepoint 名称。

netatop-bpf 不属于传统 netatop 内核模块，通常无需安装 `linux-headers-$(uname -r)` 或 DKMS，也不必重新编译内核。

## 3. Step 2：安装 Atop 与构建依赖

```bash
sudo apt update
sudo apt install -y atop git build-essential clang llvm \
    libelf-dev zlib1g-dev pkg-config

atop -V
apt-cache policy atop
clang --version
```

Ubuntu 24.04 的 Atop 2.10.0 支持 netatop-bpf。可先运行 `sudo atop 1` 检查基本监控是否正常，按 `q` 退出。

## 4. Step 3：获取源码及子模块

推荐分阶段下载，避免网络中断导致主仓库重复下载。

```bash
mkdir -p ~/opensource
cd ~/opensource
git clone --depth=1 https://github.com/bytedance/netatop-bpf.git
cd netatop-bpf
git submodule update --init --recursive --depth=1 --jobs=4
```

也可以一次完成：

```bash
# 仅在目标目录不存在时使用
git clone --recurse-submodules --shallow-submodules --depth=1 \
    https://github.com/bytedance/netatop-bpf.git
```

### 4.1 下载中断如何恢复

如果出现 `destination path 'netatop-bpf' already exists and is not an empty directory`，不要直接删除目录，先检查：

```bash
cd ~/opensource/netatop-bpf
git status
git log -1
git submodule sync --recursive
git submodule update --init --recursive --depth=1 --jobs=4
```

如果遇到浅克隆找不到指定 commit，可去掉 `--depth=1` 重试；必要时对已存在的浅克隆子模块执行 `git fetch --unshallow`，再更新。不要使用 `git submodule update --remote` 替换项目指定版本。

如果主仓库本身不完整，先将旧目录改名备份，再重新 clone：

```bash
cd ~/opensource
mv netatop-bpf "netatop-bpf.incomplete.$(date +%s)"
git clone --depth=1 https://github.com/bytedance/netatop-bpf.git
cd netatop-bpf
git submodule update --init --recursive
```

### 4.2 验证子模块

```bash
git submodule status --recursive
git ls-tree HEAD bpftool libbpf
```

| 前缀 | 含义 |
|---|---|
| 空格 | 已检出主仓库要求的版本 |
| `-` | 未初始化 |
| `+` | 当前 commit 与要求不一致 |
| `U` | 合并冲突 |

例如此前遇到 `-... bpftool`、`+... libbpf`，需要继续更新。执行下面命令，无输出才说明没有这类异常状态：

```bash
git submodule status --recursive | grep -E '^[-+U]'
```

记录源码版本，便于复现：

```bash
git rev-parse HEAD
grep -n 'SEC("tracepoint' netatop.bpf.c
```

## 5. Step 4：编译

```bash
cd ~/opensource/netatop-bpf
make
ls -lh ./netatop
file ./netatop
```

首次建议串行编译。失败时查看详细日志：

```bash
make V=1
```

## 6. Step 5：选择启动方式（二选一）

### 6.1 方式 A：不安装，直接运行（开发测试推荐）

```bash
cd ~/opensource/netatop-bpf
sudo ./netatop
```

程序自身创建后台进程，无需 `&`，也无需 `make install` 或 systemd 服务。必须保持 netatop 运行，Atop 才能获得网络数据。

停止手动启动的程序（确认没有其他同名服务实例）：

```bash
pgrep -a -x netatop
sudo pkill -TERM -x netatop
```

### 6.2 方式 B：安装 systemd 服务（长期部署推荐）

先停止手动启动的实例，避免两个进程争用 Socket。再执行：

```bash
cd ~/opensource/netatop-bpf
sudo make install
sudo systemctl daemon-reload
sudo systemctl enable --now netatop-bpf.service
sudo systemctl status netatop-bpf.service --no-pager
systemctl cat netatop-bpf.service
```

服务名为 `netatop-bpf.service`，程序名为 `netatop`。上游服务采用 oneshot 和后台派生进程方式，因此 `active (exited)` 本身不能证明失败或成功，必须检查实际进程及 Socket。

停止或取消开机启动：

```bash
sudo systemctl disable --now netatop-bpf.service
pgrep -a -x netatop
```

## 7. Step 6：验证采集链路

```bash
pgrep -a -x netatop
ls -l /run/netatop-bpf-socket
sudo ss -xlp | grep netatop
sudo atop -n -N 1
```

此前实际启动日志包含 `handle_tp_send`、`handle_tp_recv` 和 `tgid_net_stat: created successfully`，说明对象解析和 Map 创建成功；仍需通过进程、Socket 及流量验证确认挂载和采集。

可选：检查 BPF 程序和 Map：

```bash
sudo apt install -y linux-tools-common linux-tools-$(uname -r)
sudo bpftool prog show | grep -E 'handle_tp_send|handle_tp_recv'
sudo bpftool map show | grep tgid_net_stat
sudo bpftool perf show
```

若系统 bpftool 不可用，可用项目构建产物（先查找实际路径）：

```bash
find . -type f -name bpftool -executable
```

## 8. Step 7：TCP/UDP 功能测试

```bash
sudo apt install -y iperf3
```

终端 A：

```bash
sudo atop -n -N 1
```

终端 B：

```bash
iperf3 -s -B 127.0.0.1
```

终端 C：依次执行以下测试（每次 30 秒，避免在生产网络上直接进行压力测试）：

```bash
iperf3 -c 127.0.0.1 -b 100M -t 30
iperf3 -c 127.0.0.1 -u -b 100M -t 30
iperf3 -c 127.0.0.1 -b 100M -R -t 30
iperf3 -c 127.0.0.1 -u -b 100M -R -t 30
```

预期：正向测试客户端发送、服务端接收统计增长；反向测试相反。100 Mbps 对应理论 12.5 MB/s，实际值可能不同。截图中已经观察到 RNET/SNET 非零，说明有进程网络统计，但尚未证明四种流量场景的准确性。

## 9. Step 8：配置历史记录（10 秒采样）

```bash
sudo cp -a /etc/default/atop /etc/default/atop.bak
sudoedit /etc/default/atop
```

保留其他已有配置，修改以下参数：

```ini
LOGINTERVAL=10
LOGGENERATIONS=7
```

默认日志目录通常为 `/var/log/atop`。7 天为建议值，可按磁盘空间调整。

```bash
sudo systemctl enable atop.service
sudo systemctl restart atop.service
ps -ef | grep '[a]top'
systemctl list-timers --all | grep atop
ls -lh /var/log/atop/
```

预期启动命令类似 `/usr/bin/atop -w /var/log/atop/atop_20261218 10`。

注意实时命令的 `1` 秒刷新周期与后台历史记录的 `10` 秒采集周期相互独立。10 秒采样每天 8640 次，是 600 秒采样的 60 倍；实际磁盘增长量需要测量。

## 10. Step 9：精简 Atop 界面（隐藏独立 CPU 行）

对于多核机器，上半屏的每核 CPU 信息会挤占进程列表。

临时精简启动：

```bash
sudo atop -l -n -N 1
```

`-l` 启动时默认隐藏独立 CPU 行，并限制磁盘为 5 行、网卡为 3 行。运行中按小写 `l` 可调整各类资源的显示上限。`f` 切换固定系统统计行数模式，并非单纯隐藏非活跃资源。

### 10.1 通用启动参数（以实际 `atop -h` 为准）

以下参数来自用户提供的本机帮助输出。命令行参数带 `-`，交互按键不带 `-`；并非所有命令行参数都有同名交互功能。

| 参数 | 功能 |
|---|---|
| `-B` | 系统统计图形条形图模式 |
| `-H` | 条形图不按类别细分 |
| `-V` | 显示版本 |
| `-a` | 显示或记录全部进程，而非仅活跃进程 |
| `-R` | 计算进程 PSS（额外采集开销） |
| `-W` | 获取每个线程的 WCHAN 字符串 |
| `-P labels` | 输出指定标签的可解析文本 |
| `-J labels` | 输出指定标签的 JSON |
| `-Z` | 可解析输出中的命令（行）不含空格 |
| `-L length` | 非屏幕输出行宽，默认 80 |
| `-z regex` | 将正则匹配的环境变量附加在命令行前 |
| `-f` | 固定系统统计显示行数 |
| `-F` | 禁止系统资源排序 |
| `-G` | 不显示已退出进程 |
| `-l` | 限制部分系统资源的显示行数 |
| `-y` | 显示进程内部线程 |
| `-Y` | 配合 `-y` 对线程排序 |
| `-1` | 显示每秒平均值，而非采样区间总值 |
| `-x` | 高资源占用时不使用颜色提示 |

### 10.2 进程视图及排序

下表的启动参数及大小写依据本机帮助；常用视图和排序可在交互界面按对应字母切换。

| 启动参数 | 对应按键 | 功能 |
|---|---|---|
| `-g` | `g` | 综合进程信息（默认） |
| `-m` | `m` | 内存信息 |
| `-d` | `d` | 磁盘 I/O 信息 |
| `-n` | `n` | 网络信息 |
| `-s` | `s` | 调度信息 |
| `-v` | `v` | PPID、用户/组及日期时间等 |
| `-c` | `c` | 进程完整命令行 |
| `-X` | `X` | 进程 cgroup v2 信息 |
| `-o` | `o` | 自定义进程字段 |
| `-u` | `u` | 按用户聚合 |
| `-p` | `p` | 按同名程序聚合 |
| `-j` | `j` | 按容器/Pod 聚合 |
| `-C` | `C` | CPU 排序（默认） |
| `-M` | `M` | 内存排序 |
| `-D` | `D` | 磁盘活动排序 |
| `-N` | `N` | 网络活动排序 |
| `-E` | `E` | GPU 活动排序（需要相关数据） |
| `-A` | `A` | 按最活跃资源自动排序 |

### 10.3 常用交互操作

| 按键 | 功能 |
|---|---|
| `l` | 调整系统资源行数限制 |
| `f` | 切换固定系统统计行数 |
| `F` | 切换系统资源排序 |
| `a` | 切换全部进程/活跃进程 |
| `y` | 切换线程显示 |
| `Y` | 配合线程视图排序 |
| `1` | 切换区间总值与每秒平均值 |
| `t` | 实时立即采样；回放时下一条 |
| `T` | 回放上一条 |
| `b` | 回放跳转指定时间 |
| `r` | 回放返回文件起始位置 |
| `q` | 退出 |
| `z` | 暂停采集 |

### 10.4 实用组合

```bash
sudo atop -l -g -C 1       # 精简系统行，综合视图，CPU 排序
sudo atop -l -n -N -1 1    # 网络视图，网络排序，每秒平均值
sudo atop -l -m -M 1       # 内存视图，内存排序
sudo atop -l -d -D 1       # 磁盘视图，磁盘排序
sudo atop -l -y -Y -C 1    # 展开并排序线程
sudo atop -l -s -C 1       # 调度视图
```

`-l` 只改变界面显示，不会减少后台历史采集的数据量。`-1` 是数字 1 的选项，与最后的位置参数 `1`（采样间隔）不同。

## 12. 历史回放及程序化导出

### 12.1 原始日志参数（本机帮助）

| 参数 | 功能 |
|---|---|
| `-w file` | 写入压缩原始日志 |
| `-r [file]` | 读取压缩原始日志 |
| `-r y` / `-r yy` | 昨天 / 前天的日志，可重复 `y` |
| `-r -` | 从标准输入读取原始日志 |
| `-S` | 午夜前自动结束采集，而非按样本数停止 |
| `-b [YYYYMMDD]hhmm[ss]` | 开始显示时间 |
| `-e [YYYYMMDD]hhmm[ss]` | 结束显示时间 |
| `interval` | 采样间隔（秒，最小 0） |
| `samples` | 采样次数（最小 1） |

```bash
sudo atop -w /tmp/atop_test.raw 10 6
sudo atop -r /tmp/atop_test.raw
sudo atop -r y
sudo atop -r /var/log/atop/atop_20261218 -b 20261218103500 -e 20261218103600
```

注意：Atop 与 Atopsar 的同名参数可能不同，例如 Atop 的 `-S` 是午夜前结束采集，而 Atopsar 的 `-S` 是重复时间戳；Atop 的 `-P` 是可解析输出，Atopsar 的 `-P` 是特定报告。不要混用。

### 12.2 回放与导出示例


```bash
# 回放当天日志
sudo atop -r /var/log/atop/atop_$(date +%Y%m%d)

# 网络视图
sudo atop -n -N -r /var/log/atop/atop_$(date +%Y%m%d)

# 指定时间段
sudo atop -r /var/log/atop/atop_$(date +%Y%m%d) -b 0900 -e 1000

# 实时结构化文本
sudo atop -P PRG,PRC,PRM,PRD,PRN 10

# JSON（Atop 2.10 支持）
sudo atop -J PRG,PRC,PRM,PRD,PRN 10

# 历史导出
sudo atop -J PRG,PRC,PRM,PRD,PRN \
    -r /var/log/atop/atop_$(date +%Y%m%d) > atop_history.json
```

| Label | 内容 |
|---|---|
| PRG | 进程基本信息 |
| PRC | CPU |
| PRM | 内存 |
| PRD | 磁盘 I/O |
| PRN | 网络 |

持续输出可能包含多个采样对象，不能直接假设整个文件是单个 JSON 文档。安装之前的历史记录不会自动补齐网络数据。

## 13. 历史异常时间点定位与故障分析（atopsar）

### 13.1 交互式选择时间点

```bash
LOG=/var/log/atop/atop_20261218
sudo atop -r "$LOG"
```

| 快捷键 | 功能 |
|---|---|
| `t` / `T` | 下一个 / 上一个采样点 |
| `b` | 跳转至指定时间（按屏幕提示输入，例如 1035） |
| `r` | 回到文件起始位置 |
| `g` / `m` / `d` / `n` | 综合 / 内存 / 磁盘 / 网络视图 |
| `C` / `M` / `D` / `N` | 按 CPU / 内存 / 磁盘 / 网络排序 |
| `q` | 退出 |

10 秒采样时，相邻记录通常间隔 10 秒；如果服务曾停止，记录之间可能存在空档。回放只能定位已经记录的采样点，不能还原未采集的瞬时数据。

```bash
# 从 10:35 开始（使用 Ubuntu 24.04 手册规定的 hhmm 格式）
sudo atop -r "$LOG" -b 1035

# 指定时间段
sudo atop -r "$LOG" -b 1030 -e 1100

# 直接查看网络视图并按网络排序
sudo atop -r "$LOG" -b 1030 -e 1100 -n -N

# 精确到秒的时间筛选（hhmmss）
sudo atop -r "$LOG" -b 103530 -e 103600
```

时间应与日志所在机器的时区一致。采样时间通常是统计区间结束时间，例如 10:35:40 的 10 秒采样主要反映此前 10 秒的活动。

### 13.2 自动扫描异常时间点

`atopsar` 随 atop 软件包提供，可直接读取原始二进制日志，不需要重新采集。

```bash
# 所有报告中的异常行
sudo atopsar -AMS -r "$LOG" | grep -E '[*+][[:space:]]*$'

# 只查看临界异常
sudo atopsar -AMS -r "$LOG" | grep -E '[*][[:space:]]*$'

# 同时保留以下划线结尾的报告表头（若版本使用此格式）
sudo atopsar -AMS -r "$LOG" | grep -E '[_*+][[:space:]]*$'

# 保存完整报告，避免过滤时丢失上下文
sudo atopsar -AMS -r "$LOG" > atopsar_full.txt
```

| 参数或标记 | 含义 |
|---|---|
| `-A` | 全部报告 |
| `-M` | 添加资源阈值标记 |
| `-S` | 每行重复时间戳，便于过滤 |
| `+` | 接近临界阈值 |
| `*` | 达到临界阈值 |

没有匹配行不代表系统正常；部分错误、延迟及资源压力指标不一定有阈值标记。过滤结果没有表头时，应查看对应的完整报告。

### 13.3 分类检查 CPU、内存、磁盘及网络

| 类型 | 命令 |
|---|---|
| CPU（总体及各核） | `sudo atopsar -c -MS -r "$LOG"` |
| 系统负载 | `sudo atopsar -p -MS -r "$LOG"` |
| 进程及线程活动 | `sudo atopsar -P -S -r "$LOG"` |
| 内存及 Swap | `sudo atopsar -m -MS -r "$LOG"` |
| 换页及 OOM | `sudo atopsar -s -MS -r "$LOG"` |
| 磁盘 I/O | `sudo atopsar -d -MS -r "$LOG"` |
| 网络接口吞吐 | `sudo atopsar -i -MS -r "$LOG"` |
| 网络接口错误及丢包 | `sudo atopsar -I -S -r "$LOG"` |
| TCP 错误及重传 | `sudo atopsar -T -S -r "$LOG"` |
| UDP IPv4 / IPv6 | `sudo atopsar -u -U -S -r "$LOG"` |
| PSI 资源压力 | `sudo atopsar -B -S -r "$LOG"` |

```bash
sudo atopsar -c -MS -r "$LOG" | grep -E '[_*+][[:space:]]*$'
sudo atopsar -d -MS -r "$LOG" | grep -E '[_*+][[:space:]]*$'

# 即使没有异常标记，也要独立检查网络错误和 PSI
sudo atopsar -I -T -u -U -B -S -r "$LOG" -b 1035 -e 1036
```

CPU 异常示意（模拟数据，列有所简化，不是实际 atopsar 输出格式）：

```text
TIME      CPU   usr%  sys%  wait%  idle%
10:35:10  all     12     8      0     80
10:35:20  all     15    10      0     75
10:35:30  all     55    20      0     25 +
10:35:40  all     75    23      0      2 *
10:35:50  all     70    28      0      2 *
10:36:00  all     20    10      0     70
```

按下节示例阈值，10:35:30 开始出现 CPU 预警，10:35:40 至 10:35:50 达到临界值。

### 13.4 找出异常时间段资源占用最高的进程

| 参数 | 含义 |
|---|---|
| `-O` | CPU TOP 3 |
| `-G` | 常驻物理内存 TOP 3 |
| `-D` | 磁盘传输 TOP 3 |
| `-N` | IPv4/IPv6 socket 传输 TOP 3 |

```bash
sudo atopsar -O -r "$LOG"
sudo atopsar -G -r "$LOG"
sudo atopsar -D -r "$LOG"
sudo atopsar -N -r "$LOG"

# 同时分析四项资源 TOP 3
sudo atopsar -OGDN -S -r "$LOG" -b 1035 -e 1036
```

以上 TOP 3 报告需要历史文件。网络 TOP 3 依赖日志记录时 netatop-bpf 已正常工作。CPU 进程占用率可能超过 100%（多核）；磁盘及网络 TOP 3 的占比是进程资源活动占比，不是物理设备利用率。

CPU TOP 3 示意（模拟数据）：

```text
10:35:30  1234 controller 185%  2345 iot  78%  3456 system_mgr 20%
10:35:40  1234 controller 390%  2345 iot 110%  3456 system_mgr 35%
10:35:50  1234 controller 420%  2345 iot 125%  3456 system_mgr 42%
```

### 13.5 自定义异常阈值
创建编辑 `/etc/atoprc`或者`~/.atoprc'`（保留其他已有配置）：

```bash
sudoedit /etc/atoprc
```

```text
cpucritperc 90
memcritperc 90
dskcritperc 90
netcritperc 90
swpcritperc 80
almostcrit 90
```

这些是建议初始值，不是软件默认值。`almostcrit` 表示临界阈值的百分比，而不是独立的资源占用率。

| 资源 | 预警阈值（示例） | 临界阈值 |
|---|---:|---:|
| CPU | 72% | 80% |
| 内存 | 81% | 90% |
| 磁盘 | 63% | 70% |
| 网络 | 72% | 80% |
| Swap | 72% | 80% |

修改后重新运行 atopsar 即可按新阈值分析旧日志，不需要重新采集。阈值标记以各报告实际实现为准；网卡速率未知时不能可靠计算繁忙率，内存也应结合缓存、可用内存和 PSI 判断。

### 13.6 异常指标速查

| 分类 | Atop 指标 | 排查方向 |
|---|---|---|
| CPU | sys / user | 内核开销 / 应用计算量 |
| CPU | wait | I/O 等待相关的 CPU 空闲时间 |
| 调度 | RDELAY / avg1 | 调度等待 / 系统负载 |
| 内存 | avail / RGROW | 可用内存 / RSS 增长 |
| 内存 | oomkill / swout | OOM / 换出活动 |
| 磁盘 | busy / avio | 磁盘繁忙率 / 平均请求耗时 |
| 磁盘 | BDELAY / avq（atopsar: avque） | 任务块 I/O 等待 / 队列积压 |
| 网络 | tcprs / udpie | TCP 重传 / UDP 接收错误 |
| 网络 | drpi / drpo | 网卡接收 / 发送丢包 |
| 网络 | erri / erro | 网卡接收 / 发送错误 |
| PSI | cpusome | CPU 竞争 |
| PSI | memfull / iofull | 内存 / I/O 压力导致所有非空闲任务停顿 |

ROS2 DDS 即使网卡利用率较低，也可能因 UDP 缓冲区溢出、CPU 调度延迟或 I/O 阻塞出现通信异常。应结合网络错误、PSI、调度延迟及应用日志判断，而不是只依赖资源阈值。

### 13.7 完整故障排查流程

```mermaid
flowchart TD
    A[Atop 历史日志] --> B[Atopsar 扫描异常标记及错误指标]
    B --> C[定位异常时间范围]
    C --> D[查看四类资源 TOP 3 进程]
    D --> E[Atop 交互式回放]
    E --> F[关联 journalctl 与 ROS2 应用日志]
```

```bash
LOG=/var/log/atop/atop_20261218

# 1. 扫描全天异常
sudo atopsar -AMS -r "$LOG" | grep -E '[_*+][[:space:]]*$'

# 2. 检查异常时段 TOP 3
sudo atopsar -OGDN -S -r "$LOG" -b 1035 -e 1036

# 3. 交互式回放（可向前扩大时间范围）
sudo atop -r "$LOG" -b 1035 -e 1036

# 4. 关联系统及内核日志
sudo journalctl --since '2026-12-18 10:35:00' --until '2026-12-18 10:36:00'
sudo journalctl -k --since '2026-12-18 10:35:00' --until '2026-12-18 10:36:00'
```

10 秒采样每天约 8640 条，优先使用 atopsar 批量筛选，再用 atop 定位具体进程。短于采样间隔的峰值可能被平均化；未读取实际 raw 日志，以上异常输出均为模拟数据。

## 14. 性能开销与统计边界

```bash
sudo apt install -y sysstat
pids=$(pgrep -x 'atop|netatop' | paste -sd,)
[ -n "$pids" ] && sudo pidstat -u -r -d -p "$pids" 1
sudo du -sh /var/log/atop/
cat /sys/devices/system/cpu/possible
```

实际启动日志显示 `tgid_net_stat` 为 PERCPU_HASH（type 5），value 64 B，最大 40960 条。按满容量估算 value 空间：`40960 × 64 × possible CPU 数量`。20 个 possible CPU 时约 50 MiB，不包含 key、哈希表及内核管理开销，也不能将此数值当作实测内存消耗。

统计边界：TGID 级网络数据不保证独立 TID 统计；不覆盖共享内存 IPC；不等同于物理网卡字节数、TCP 重传字节数或链路层开销。ROS2 DDS 的 UDP/TCP socket 流量可以测试，Fast DDS Data Sharing 等共享内存流量不在该统计范围内。负数返回值、MSG_PEEK、进程退出等边界场景需要专项验证。

## 15. 常见问题

| 现象 | 处理方法 |
|---|---|
| clone 目标目录已存在 | 检查主仓库，继续更新子模块 |
| 子模块出现 - 或 + | `git submodule update --init --recursive` |
| clang / llvm-strip 缺失 | 安装 clang / llvm |
| BPF 加载或挂载失败 | 检查 BTF、tracepoint、权限和 libbpf 日志 |
| Socket 不存在 | 检查 netatop 是否仍在运行 |
| atop 网络列为空 | 检查 Atop 版本、Socket、进程与 BPF 挂载 |
| 网络数据为 0 | 用 iperf3 产生持续流量，并检查 Map |
| systemd 显示 active (exited) | 检查后台进程，不能只看服务状态 |
| lsmod 找不到 netatop | eBPF 版本不是传统内核模块，使用 bpftool |
| CPU 行占满屏幕 | 使用 `atop -l` 或 `maxlinecpu 0` |

服务日志：

```bash
sudo journalctl -u netatop-bpf.service -n 100 --no-pager
sudo journalctl -u atop.service -n 100 --no-pager
```

## 16. 验收清单

- [ ] 内核 BTF 和两个 socket tracepoint 存在。
- [ ] Atop 版本支持 netatop-bpf，所有子模块 commit 正确。
- [ ] netatop 编译成功，进程和 Unix Socket 正常。
- [ ] TCP/UDP 正向及反向测试中对应进程流量变化正确。
- [ ] 后台 Atop 按 10 秒采样，历史回放可见网络数据。
- [ ] 多核 CPU 显示行已精简。
- [ ] 能使用 atopsar 扫描历史异常、查看 TOP 3 并跳转到对应采样时间。
- [ ] CPU、内存、日志磁盘开销满足部署要求。

本指南整合官方资料及此前实际终端输出；第 10、12 章以本机 `atop -h` 为启动参数依据，交互回放按键另参考 Ubuntu 24.04 atop(1)，不将所有命令行选项视为快捷键。未在本次对话中重新搭建 Ubuntu 24.04 虚拟机做完整安装或压力测试。生产部署前请完成上述验收。

## 参考资料

- [netatop-bpf 官方仓库及 README](https://github.com/bytedance/netatop-bpf)
- [netatop-bpf Makefile](https://github.com/bytedance/netatop-bpf/blob/main/Makefile)
- [netatop-bpf BPF 源码](https://github.com/bytedance/netatop-bpf/blob/main/netatop.bpf.c)
- [Atop 官方仓库](https://github.com/Atoptool/atop)
- [Ubuntu 24.04 atop(1)](https://manpages.ubuntu.com/manpages/noble/man1/atop.1.html)
- [Ubuntu 24.04 atoprc(5)](https://manpages.ubuntu.com/manpages/noble/man5/atoprc.5.html)
- [Linux 6.8 Socket tracepoint 源码](https://github.com/torvalds/linux/blob/v6.8/include/trace/events/sock.h)
- [Ubuntu 24.04 atopsar(1)](https://manpages.ubuntu.com/manpages/noble/man1/atopsar.1.html)
