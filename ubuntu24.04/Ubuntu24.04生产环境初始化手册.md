# Ubuntu 24.04 生产环境初始化手册

按顺序执行。`sudo` 只用于管理操作；有现网业务时先开维护窗口，保留控制台和第二个 SSH 会话。示例网段和主机名必须替换。

## 目录与 CentOS 章节对照

以 [CentOS 7.9 生产环境初始化手册](../centos7.9/CentOS7.9生产环境初始化手册.md)的 28 个主题为基准。下表是执行导航；同一阶段内先检查，再按主机角色变更，不把调优项当成必做项。

| Ubuntu 执行阶段 | 对应 CentOS 章节 |
| --- | --- |
| 第 1 节：硬件、系统与软件源 | 1 硬件与系统、2 软件源、3 基础工具、4 补丁 |
| 第 2 节：主机名、时间和网络 | 5 主机名与 hosts、6 时区与时间同步 |
| 第 3 节：账号、安全与审计 | 7 服务盘点、8 账号策略、9 SSH、10 强制访问控制（Ubuntu 用 AppArmor）、11 防火墙、12 Fail2ban、14 auditd |
| 第 4 节：存储与系统参数 | 13 `/tmp`、15 Swap、16 THP、17 挂载、18 I/O 调度、19 sysctl、20 文件句柄、21 网卡、22 SysRq、28 Core Dump |
| 第 5 节：应用工具、日志与上线 | 23 JDK、24 Maven、25 诊断工具、26 Docker、27 日志 |

## 1. 硬件、系统与软件源

```bash
cat /etc/os-release
uname -m
free -h
lsblk -f
ip -br addr
apt-cache policy
```

确认 `VERSION_CODENAME=noble`、体系结构、盘与网卡。检查 `/etc/apt/sources.list.d/ubuntu.sources` 或实际生效的源配置，内网源须保留签名验证，覆盖 `noble`、`noble-updates`、`noble-security`；不使用 CentOS Yum 源或 `trusted=yes`。

### 中国大陆服务器：切换 APT 镜像

默认源下载慢时，可先试清华 TUNA 镜像；实际速度以服务器所在网络为准。已有受管内网源的主机按组织要求配置，不改用公网镜像。以下步骤适用于使用 `ubuntu.sources` 的主机；如实际生效的源定义在别处，请修改对应文件，不要重复添加同一套源。

```bash
dpkg --print-architecture
sudo cp -a --no-clobber /etc/apt/sources.list.d/ubuntu.sources /etc/apt/sources.list.d/ubuntu.sources.bak
sudoedit /etc/apt/sources.list.d/ubuntu.sources
```

按 `dpkg --print-architecture` 的输出修改 Ubuntu 官方源各段（含安全更新段）的 `URIs:`，不要改第三方源：

- `amd64`：`URIs: https://mirrors.tuna.tsinghua.edu.cn/ubuntu/`
- `arm64`：`URIs: https://mirrors.tuna.tsinghua.edu.cn/ubuntu-ports/`

保留原有 `Suites:`、`Components:` 和 `Signed-By:`，确保 `noble-security` 仍启用。保存后执行下面的 `sudo apt update`，确认没有证书、签名或下载错误再继续。如果新源不可用，用 `sudo cp -a /etc/apt/sources.list.d/ubuntu.sources.bak /etc/apt/sources.list.d/ubuntu.sources` 恢复备份，再执行 `sudo apt update`。

```bash
sudo apt update
apt list --upgradable
sudo apt install curl ca-certificates rsync lsof jq dnsutils sysstat
sudo apt upgrade
```

依次刷新索引、审查更新、装基础工具、在窗口内升级。若 `/run/reboot-required` 存在，安排重启并复验；不要直接配置无人值守自动重启。

## 2. 主机名、时间和网络

审批主机名后用 `sudo hostnamectl set-hostname app-01` 设置，核对 `getent hosts app-01` 与 DNS；必要时用 `sudoedit /etc/hosts` 修正已有本机映射，不写入漂移的业务地址。用 `timedatectl status` 检查时区和同步，按策略用 `sudo timedatectl set-timezone UTC` 设置时区。使用内部 NTP 的节点按[集群手册](Ubuntu24.04内网集群服务器增量配置手册.md)配置。

静态地址、DNS、双会话 SSH 验证、UFW 的安装前检查与回退，按[基本操作手册](基本操作手册.md)第 3 节执行。启用 UFW 前先放行真实管理网和 SSH 端口，不在唯一 SSH 连接中切换管理地址。

## 3. 账号、安全与审计

```bash
sudo adduser opsuser
sudo adduser opsuser sudo
sudo sshd -t
sudo aa-status
systemctl list-unit-files --state=enabled
```

前两条仅用于创建已审批的运维账号并授权，不给业务账号加入 `sudo`。配好公钥后另开会话验证，再按基线禁用 root SSH 和不需要的认证方式。`sshd -t` 校验语法；`aa-status` 检查 AppArmor，而非照搬 `setenforce`。逐个核对启用单元，用业务依赖决定是否停用。不要批量停服务或关闭 AppArmor。

有审计要求时在审批后安装 `sudo apt install auditd`，按站点规则放入 `/etc/audit/rules.d/`，用 `sudo augenrules --check` 检查是否需更新，经审核再 `sudo augenrules --load`，用 `sudo auditctl -l` 验证。设置日志容量、保留及远端归档；SSH 有额外暴力尝试防护需求再评估 fail2ban，先验证日志来源并避免封禁管理入口。

### 服务、SSH 与主机防护

1. 用 `systemctl list-units --type=service --state=running` 和 `systemctl list-sockets` 盘点运行中的服务与套接字。对候选单元先记录 `systemctl is-enabled`、`systemctl is-active` 和 `systemctl list-dependencies --reverse` 的结果，再按审批逐个停用；回退时恢复原有启用和运行状态。
2. 用 `id opsuser`、`sudo -l -U opsuser` 核对权限。按本地或集中身份策略核对密码期限（本地账号可用 `sudo chage -l opsuser`）；修改 PAM 前先备份并保留控制台，不对系统账号套用交互账号策略。
3. 在 `/etc/ssh/sshd_config.d/` 中维护站点 SSH 策略。确认公钥登录和 `sudo` 可用后，按策略配置 `PermitRootLogin no`、`PasswordAuthentication no`；如有基于键盘交互的 MFA，保留其认证链。备份原配置，执行 `sudo sshd -t`，再用 `sudo sshd -T`（涉及 `Match` 时用 `-C` 指定实际连接条件）确认生效值。运行 `sudo systemctl reload ssh.service` 后另开连接验证；失败时从原会话恢复配置并重新校验、加载。此流程不涉及变更 SSH 监听端口。
4. Ubuntu 使用 AppArmor。用 `sudo aa-status` 核对加载和强制执行状态，有拒绝时先查 `sudo journalctl -k`，不要全局禁用。UFW 规则和回退按[基本操作手册](基本操作手册.md)执行，端口按[统一规划规范](服务器端口统一规划规范.md)开通；复核 `sudo ufw status verbose`。Docker 发布端口还须按 Docker 手册单独检查。
5. Fail2ban 仅在明确有需求时安装。在 `/etc/fail2ban/jail.d/` 添加站点配置，核对 `sshd` jail 的日志来源和管理网白名单；先运行 `sudo fail2ban-client -t`，加载后用 `sudo fail2ban-client status sshd` 核查。误封时从控制台解除对应地址的封禁并修正策略。

## 4. 存储与系统参数

下列调优不是统一默认值。先记录原值和性能基线，每次只改一类，在维护窗口验证业务和重启持久性。

| 项目 | 检查 | 配置与回退 |
| --- | --- | --- |
| `/tmp` 加固 | `findmnt -T /tmp` | 先区分普通目录与独立挂载，测试安装、升级和运行是否依赖执行权限；仅在独立挂载且完成验证后考虑 `nodev`、`nosuid`、`noexec`。备份挂载配置并保留控制台，失败时恢复原选项。 |
| Swap | `swapon --show`、`free -h`、`sysctl vm.swappiness` | 按内存压力及业务要求配置；不直接执行 `swapoff -a`。记录原有交换设备和设置，回退时恢复配置并确认目标交换设备已启用。 |
| THP | `cat /sys/kernel/mm/transparent_hugepage/enabled` | 按业务要求测试 `always`、`madvise` 或 `never`；需要持久化时按主机引导方式配置 `transparent_hugepage=`，重启后核对方括号中的值。回退时移除站点改动并重新生成相应引导配置。 |
| 数据盘挂载 | `lsblk -f`、`findmnt -T /data` | 按[新增数据盘教程](新增数据盘挂载教程.md)或 [LVM 教程](LVM数据盘配置教程.md)实施。修改前备份 `/etc/fstab`，用 `sudo findmnt --verify --verbose` 检查；失败时还原文件并核对实际挂载。 |
| I/O 调度 | `lsblk -o NAME,TYPE,ROTA,SCHED` | 按实际块设备和其支持的调度器测试，不照搬 CentOS 设置。确认收益后才按设备匹配编写持久化 udev 规则；回退时移除规则并恢复原调度器。 |
| 网卡 | `ip -s link`、`sudo ethtool -k 接口名` | `接口名` 替换为实际网卡。只在有丢包、吞吐或延迟证据时调整 MTU、队列或 offload；先验证临时变更，再按实际网络管理方式持久化，回退时恢复原值。 |
| SysRq | `sysctl kernel.sysrq` | 按安全与故障恢复策略选择允许操作的掩码，用站点 sysctl 文件持久化；回退时恢复原文件和运行值。 |
| Core Dump | `sysctl kernel.core_pattern`、`systemctl show 服务名 -p LimitCORE` | 先确认实际转储处理器；按服务决定是否允许转储、存放路径和保留周期。需调整时用服务 drop-in 设置 `LimitCORE=`，重启服务复核；回退时仅移除本次 drop-in。 |

- 先按[数据盘手册](新增数据盘挂载教程.md)完成 `/data`，区分挂载前的底层目录和挂载后权限。服务按需配置 `RequiresMountsFor=/data`。不要把 `uid=` 或 `gid=` 写进 ext4 挂载选项。
- 用 `swapon --show`、`sysctl vm.swappiness`、`cat /sys/kernel/mm/transparent_hugepage/enabled`、`lsblk -o NAME,ROTA,SCHED` 记录 Swap、THP 和 I/O 调度现状。不要全局关闭或套用 CentOS 的调优值；按组件测试后决定。
- 持久内核参数用 `/etc/sysctl.d/`，先用 `sysctl` 记录旧值，再用 `sudo sysctl -p /etc/sysctl.d/具体文件.conf` 应用并逐项复核。systemd 服务的文件句柄使用 drop-in 中的 `LimitNOFILE=`，用 `systemctl show 服务名 -p LimitNOFILE` 核对；不要把登录 shell 的 `ulimit` 当成服务配置。
- `/tmp` 的 `noexec`、SysRq、Core Dump、网卡 offload 均按应用和安全基线评估，避免全机无差别改动。Core Dump 可能包含密钥；明确访问权限、磁盘配额和保留周期。

## 5. 应用工具、日志与上线

需要 Java 构建环境时先 `apt-cache policy openjdk-17-jdk maven` 核对版本，再 `sudo apt install openjdk-17-jdk maven`；用 `java -version`、`mvn -version` 确认，不按 CentOS 路径硬写 `JAVA_HOME`。容器主机按 [Docker 手册](Docker生产级安装配置运维手册.md)配置。

### 团队统一环境变量

与 CentOS 手册一致，团队自定义的登录 Shell 环境变量统一维护在 `/etc/profile.d/myenv.sh`。JDK、MySQL、Redis 等组件需要设置 `*_HOME` 或扩展 `PATH` 时，在同一个文件中追加；不要为每个组件单独创建脚本，也不要覆盖已有配置。通过 APT 安装且命令已在 `PATH` 中的工具，不必重复配置。

```bash
sudo touch /etc/profile.d/myenv.sh
sudo chown root:root /etc/profile.d/myenv.sh
sudo chmod 644 /etc/profile.d/myenv.sh
sudoedit /etc/profile.d/myenv.sh
```

例如，手动安装 JDK 时可按下面的格式配置，把路径替换为本机实际的 JDK 目录。先确认 `$JAVA_HOME/bin/java` 对应的文件存在；如果已经配置过 JDK，更新原有配置，不要另加一份。

```sh
export JAVA_HOME=/实际的/JDK目录
case ":${PATH}:" in
    *":${JAVA_HOME}/bin:"*) ;;
    *) export PATH="${JAVA_HOME}/bin:${PATH}" ;;
esac
```

保存后先用 `sh -n /etc/profile.d/myenv.sh` 检查语法；检查通过后，在当前 Bash 会话运行 `source /etc/profile.d/myenv.sh`，再用 `printenv JAVA_HOME`、`command -v java` 和 `java -version` 核对实际生效的配置。新开的登录 Bash 会话会通过 `/etc/profile` 加载该文件。文件对所有用户可读，不要存放口令或令牌。systemd 服务不会自动加载该文件，服务变量应通过对应 unit 的 `Environment=` 或 `EnvironmentFile=` 单独配置。

### 日志与上线检查

诊断时优先使用已安装的 `ip`、`ss`、`vmstat`；需要 I/O、DNS 或网卡排查时使用 `iostat -xz 1`、`dig` 和 `ethtool`（按需从 APT 安装 `ethtool`）。按站点要求在 `/etc/systemd/journald.conf.d/` 配置日志保留和容量，持久日志可设置 `Storage=persistent`，容量参数按磁盘预算选择；用 `systemd-analyze cat-config systemd/journald.conf` 核对配置，应用后用 `journalctl --disk-usage` 和 `journalctl --list-boots` 验证。本机日志不代替远端归档。

维护窗口重启后逐项确认：

- 时间同步正常，SSH 可从真实管理网访问，运维账号可执行授权操作。
- `systemctl --failed` 无新增失败项，`sudo ss -lntup` 的监听符合预期。
- `sudo findmnt --verify --verbose` 无配置错误，`findmnt -T /data` 显示预期的数据盘，不能仅凭目录存在判断挂载成功。
- 应用探针、监控、日志与审计采集均正常。

## 附录：配置变更清单

按实际变更记录文件、原值、备份、验证结果及回退人，不要求每台主机都创建下列文件。

| 范围 | 可能变更的配置 |
| --- | --- |
| 软件源与环境 | `/etc/apt/sources.list.d/ubuntu.sources`、`/etc/profile.d/myenv.sh` |
| 主机与网络 | `/etc/hostname`、`/etc/hosts`、`/etc/netplan/` 或实际使用的网络配置、时间同步服务配置 |
| 访问和审计 | `/etc/ssh/sshd_config.d/`、`/etc/ufw/`、`/etc/fail2ban/jail.d/`、`/etc/audit/rules.d/` |
| 存储与运行参数 | `/etc/fstab`、`/etc/sysctl.d/`、`/etc/udev/rules.d/`、相关服务的 systemd drop-in |
| 日志与容器 | `/etc/systemd/journald.conf.d/`、`/etc/docker/daemon.json`（如适用） |

回退时逐项恢复本次变更，不把 CentOS 或旧主机的 `/etc` 整体覆盖到 Ubuntu。
