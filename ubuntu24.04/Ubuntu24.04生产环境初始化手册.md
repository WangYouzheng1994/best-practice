# Ubuntu 24.04 生产环境初始化手册

按顺序执行。`sudo` 只用于管理操作；有现网业务时先开维护窗口，保留控制台和第二个 SSH 会话。示例网段和主机名必须替换。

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

## 4. 存储与系统参数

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

用 `journalctl --disk-usage`、`systemctl --failed`、`sudo ss -lntup` 和 `sudo findmnt --verify --verbose` 复核日志容量、失败单元、监听和挂载。维护窗口重启后，检查 SSH、数据盘、应用探针和监控。备份 `/etc` 中本次涉及的配置与业务数据；回退时逐项恢复改动，不把旧系统的 `/etc` 整体覆盖到 Ubuntu。
