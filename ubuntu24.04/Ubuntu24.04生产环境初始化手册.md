# Ubuntu 24.04 生产环境初始化手册

按顺序执行。`sudo` 只用于管理操作；有现网业务时先开维护窗口，保留控制台和第二个 SSH 会话。示例网段和主机名必须替换。

调优项先记录原值和性能基线，经业务验证后再变更。

## 目录

1. [硬件与系统信息确认（重要）](#step-01)
2. [APT 镜像源配置（重要）](#step-02)
3. [基础工具安装（重要）](#step-03)
4. [系统补丁更新（重要）](#step-04)
5. [Hostname 与 hosts 配置（重要）](#step-05)
6. [时区与时间同步（重要）](#step-06)
7. [关闭不必要服务](#step-07)
8. [用户与密码策略加固](#step-08)
9. [SSH 安全加固](#step-09)
10. [AppArmor 配置](#step-10)
11. [主机防火墙基线（重要）](#step-11)
12. [fail2ban 防暴力破解](#step-12)
13. [/tmp 分区加固](#step-13)
14. [auditd 审计日志](#step-14)
15. [Swap 与内存管理](#step-15)
16. [Transparent Huge Pages (THP) 配置](#step-16)
17. [挂载参数优化（重要）](#step-17)
18. [磁盘 I/O 调度器配置](#step-18)
19. [内核参数优化 (sysctl)](#step-19)
20. [文件句柄数限制（重要）](#step-20)
21. [网络接口优化](#step-21)
22. [SysRq 紧急调试开关](#step-22)
23. [JDK 安装与环境变量设置（重要）](#step-23)
24. [Maven 安装与环境变量设置](#step-24)
25. [常用诊断工具安装（重要）](#step-25)
26. [Docker 安装与配置](#step-26)
27. [日志配置（重要）](#step-27)
28. [Core Dump 配置](#step-28)

- [附录：配置文件变更清单](#appendix)

---

<a id="step-01"></a>

## 1. 硬件与系统信息确认（重要）

**目的：** 确认硬件配置满足生产最低要求。

```bash
# 系统版本
cat /etc/os-release
uname -r

# CPU 信息（建议 >= 4 核）
lscpu | grep -E "^CPU\(s\)|^Model name|^Thread"

# 内存（建议 >= 8G）
free -h

# 磁盘（建议根分区 >= 50G，数据盘独立挂载）
lsblk
sudo fdisk -l
df -h

# 网卡信息
ip addr show

# ---- 网络带宽与质量确认 ----
# 网卡协商速率：把网卡名换成实际接口。缺 ethtool 时先按第 3 节安装。
sudo ethtool 网卡名 | grep -E "Speed|Duplex|Link"

# 查看实际默认网关，再把网关IP换成对应地址
ip route show default
ping -c 100 -i 0.2 网关IP

# 到外网的延迟参考
ping -c 10 -i 0.2 223.5.5.5 | tail -2

# 镜像访问与下载速度初查（小文件不代表链路带宽）
curl -o /dev/null -w "下载速度: %{speed_download} bytes/s\n" https://mirrors.tuna.tsinghua.edu.cn/ubuntu/dists/noble/InRelease

# 上行带宽测试（需对端运行 iperf3 -s）
# iperf3 -c <对端IP> -t 10 -P 4
```

确认 `/etc/os-release` 的 `VERSION_CODENAME=noble`；用 `uname -m` 确认架构。

**资源基线（按业务容量调整）：**


| 项目       | 最低要求       | 推荐配置       |
| -------- | ---------- | ---------- |
| CPU      | 4 核        | 8 核+       |
| 内存       | 8G         | 16G+       |
| 系统盘      | 50G SSD    | 100G SSD   |
| 数据盘      | 独立挂载 /data | 200G+ SSD  |
| 网卡协商速率   | 千兆         | 万兆（数据库服务器） |
| 丢包率（到网关） | < 0.1%     | 0%         |
| 网关延迟     | < 1ms      | < 0.3ms    |
| 下行带宽     | >= 100MB/s | >= 500MB/s |


> **注意：** 如果内存不满足要求，需要先扩容再继续。数据盘务必独立于系统盘，方便后续扩容和故障隔离。

### 1.1 生产执行前风险确认

**目的：** 避免把“新装空白服务器初始化命令”直接套到已有业务、云主机、专线/VPN、Docker/Kubernetes 节点上，导致 SSH 锁死、网络中断、路由冲突或服务异常。

```bash
# 服务器角色与网络环境确认
hostname
cat /etc/os-release
uname -r
ip addr
ip route
cat /etc/resolv.conf
systemctl is-active systemd-networkd NetworkManager ufw docker chrony systemd-timesyncd 2>/dev/null

# 是否已有关键业务进程
ps -eo pid,ppid,user,comm,args --sort=comm | head -50
ss -tulnp

# 磁盘与挂载确认，避免误格式化或错误修改 fstab
df -hT
lsblk -f
findmnt

# 云主机/虚拟化环境参考信息
systemd-detect-virt
sudo dmidecode -s system-product-name
```

**执行策略：**

| 场景 | 执行原则 |
| --- | --- |
| 新装空白服务器 | 可按本文档顺序执行，但仍需确认云厂商、DNS、NTP、APT、Docker 网段 |
| 已有业务服务器 | 禁止直接整段复制执行，必须逐项评估影响并安排维护窗口 |
| 云主机/ECS/CVM | 不要随意停用实际使用的网络管理服务、修改 SSH 端口、覆盖 DNS/NTP；主机防火墙按本文第 11 节统一基线执行 |
| VPN/专线/多 VPC/CEN 环境 | 必须先拿到企业网段规划，重点检查 Docker、K8s、内网 DNS 路由冲突 |
| Docker/K8s 节点 | `ip_forward`、`rp_filter`、UFW/Docker 转发规则、Docker 网段必须按容器主机场景配置 |
| 数据库/Redis 服务器 | Swap、THP、ulimit、I/O 调度器可更激进，但必须在维护窗口执行 |

> **强制要求：** 涉及 SSH、防火墙、Netplan、`/etc/fstab`、`sysctl`、Docker 网络、AppArmor 的配置，必须先备份、再验证、最后保留回滚路径。生产环境不要把 `cat >`、`cat >>`、`sed -i` 当作可无限重复执行的幂等命令。

### 1.2 数据盘挂载点与目录规范

**目的：** 统一生产服务器数据盘目录语义，避免软件安装目录、业务数据目录、日志目录和备份目录混用。

本文统一以 `/data` 作为示例数据盘挂载点。`/data` 只是挂载点名称，不是强制标准；如果实际服务器数据盘挂载到 `/data1`、`/mnt/data`、`/u01` 等路径，应按现场挂载点整体替换，并在部署文档和资产台账中保持一致。

推荐目录规范：

| 目录 | 用途 | 示例 |
|---|---|---|
| `/data/module` | 基础组件安装包、解压目录、版本目录、当前版本软链接，以及组件自包含目录 | `/data/module/mysql`、`/data/module/redis7.2` |
| `/data/soft` | Java 业务工程和前端工程的发布内容 | `/data/soft/java`、`/data/soft/www` |
| `/data/source` | Java、前端等业务工程的源码和构建源文件 | `/data/source/java`、`/data/source/www` |
| `/data/backup` | 本机临时备份目录 | `/data/backup/mysql`、`/data/backup/tdengine` |
| `/data/module/{组件}` | 单个基础组件的配置、数据、日志、运行时文件、备份聚合目录 | `/data/module/redis7.2/{conf,data,logs,run,backup}` |

按第 17 节挂载数据盘，再用 `findmnt --mountpoint /data` 确认挂载来源正确。以下命令仅用于新建目录；现有目录先核对权限，不直接覆盖。

```bash
sudo mkdir -p /data/{backup,module,soft,source}
sudo chown root:root /data /data/{backup,module,soft,source}
sudo chmod 0755 /data /data/{backup,module,soft,source}
ls -ld /data /data/{backup,module,soft,source}
```

目录使用原则：

1. `/data` 下固定保留 `backup`、`module`、`soft`、`source` 四个顶层目录，组件不得自行新增其他顶层目录；
2. JDK、MySQL、Redis、Nginx、TDengine 等基础组件统一放在 `/data/module`；
3. Java 业务工程和前端工程的发布内容放在 `/data/soft`，源码和构建源文件放在 `/data/source`；
4. 本机临时备份统一放在 `/data/backup`，并按组件建立子目录；本机备份不能替代远端备份；
5. 单个基础组件的数据、日志和临时文件优先聚合在 `/data/module/{组件}` 下；
6. 生产服务进程不应拥有配置文件写权限，配置文件建议 `root:{服务用户}`、`640` 或按服务要求最小授权。

示例：

```text
/data/module/redis7.2.14/
/data/module/redis7.2 -> /data/module/redis7.2.14
/data/module/redis7.2/conf
/data/module/redis7.2/data
/data/module/redis7.2/logs
/data/module/redis7.2/run
/data/module/redis7.2/backup
```

> **注意：** 历史服务器如果已经使用 `/etc`、`/data/data`、`/data/logs`、`/run` 等旧目录，生产环境不要为了目录统一强行迁移。新部署按本文规范执行；历史实例可在维护窗口评估迁移收益、风险和回滚方案后再处理。

初始化阶段同时创建团队统一环境变量文件。后续 JDK、MySQL、Redis、TDengine 等组件只在该文件中追加自己的 `<SOFTWARE>_HOME` 和 `PATH`，不要为每个组件单独创建 profile 脚本：

```bash
sudo touch /etc/profile.d/myenv.sh
sudo chown root:root /etc/profile.d/myenv.sh
sudo chmod 0644 /etc/profile.d/myenv.sh
```

---

<a id="step-02"></a>

## 2. APT 镜像源配置（重要）

检查 `/etc/apt/sources.list.d/ubuntu.sources` 或实际生效的源配置，内网源须保留签名验证，覆盖 `noble`、`noble-updates`、`noble-security`；不要用 `trusted=yes` 绕过签名验证。

### 中国大陆服务器：切换 APT 镜像

默认源下载慢时，可先试清华 TUNA 镜像；实际速度以服务器所在网络为准。已有受管内网源的主机按组织要求配置，不改用公网镜像。以下步骤适用于使用 `ubuntu.sources` 的主机；如实际生效的源定义在别处，请修改对应文件，不要重复添加同一套源。

```bash
dpkg --print-architecture
sudo cp -a --no-clobber /etc/apt/sources.list.d/ubuntu.sources /etc/apt/sources.list.d/ubuntu.sources.bak
sudo vim /etc/apt/sources.list.d/ubuntu.sources
```

按 `dpkg --print-architecture` 的输出修改 Ubuntu 官方源各段（含安全更新段）的 `URIs:`，不要改第三方源：

- `amd64`：`URIs: https://mirrors.tuna.tsinghua.edu.cn/ubuntu/`
- `arm64`：`URIs: https://mirrors.tuna.tsinghua.edu.cn/ubuntu-ports/`

保留原有 `Suites:`、`Components:` 和 `Signed-By:`，确保 `noble-security` 仍启用。保存后执行 `sudo apt update`，确认没有证书、签名或下载错误再继续。如果新源不可用，用 `sudo cp -a /etc/apt/sources.list.d/ubuntu.sources.bak /etc/apt/sources.list.d/ubuntu.sources` 恢复备份，再执行 `sudo apt update`。

---

<a id="step-03"></a>

## 3. 基础工具安装（重要）

```bash
sudo apt update
sudo apt install curl ca-certificates rsync lsof jq dnsutils sysstat ethtool vim
vim --version
```

---

<a id="step-04"></a>

## 4. 系统补丁更新（重要）

```bash
sudo apt update
apt list --upgradable
sudo apt upgrade
```

先审查更新，再在维护窗口升级。若 `/run/reboot-required` 存在，安排重启并复验；不要配置无人值守自动重启。

---

<a id="step-05"></a>

## 5. Hostname 与 hosts 配置（重要）

审批主机名后用 `sudo hostnamectl set-hostname app-01` 设置，核对 `getent hosts app-01` 与 DNS；必要时用 `sudo vim /etc/hosts` 修正已有本机映射，不写入漂移的业务地址。

### 操作步骤

先记录当前主机名，备份 `/etc/hosts`。将 `app-01` 换成批准的名称，再用编辑器更新已有映射。

```bash
hostnamectl status
sudo cp -a /etc/hosts /etc/hosts.before-init
sudo hostnamectl set-hostname app-01
sudo vim /etc/hosts
```

在 `/etc/hosts` 中找到旧主机名对应的本机映射。例如，原来是 `127.0.1.1 ubuntu-server`，就把这一行改成：

```text
127.0.1.1 app-01
```

保留 `127.0.0.1 localhost`、IPv6 条目和其他主机的映射。已有正确映射就不用改；若站点规定通过企业 DNS 和固定管理 IP 解析本机名，不要再添加一条回环映射，也不要填入可能漂移的业务 IP。

`/etc/hosts` 保存后，新的本机查询即可使用该映射，不需要重启或重载服务。保存后执行：

```bash
hostnamectl --static
getent hosts app-01
```

第一条应输出 `app-01`。按回环示例配置时，第二条应返回 `127.0.1.1` 和 `app-01`；按企业 DNS 策略配置时，应返回预期的管理地址。`getent` 验证的是本机解析；如有其他节点需要访问，再从对应节点检查解析是否指向正确地址。

失败时恢复原主机名和 `/etc/hosts`，重新验证解析。

---

<a id="step-06"></a>

## 6. 时区与时间同步（重要）

### 设置时区

按站点策略选择时区，下面以 `Asia/Shanghai` 为例：

```bash
timedatectl list-timezones
sudo timedatectl set-timezone Asia/Shanghai
timedatectl status
```

无需重启。确认 `Time zone` 显示 `Asia/Shanghai` 和 `+0800`；若使用其他时区，则以实际设置为准。

### 验证时间同步

在 `timedatectl status` 中确认 `System clock synchronized: yes`。使用内网 Chrony 的节点按[集群手册第 6 节](Ubuntu24.04内网集群服务器增量配置手册.md#6-集群时间同步体系)配置，不同时运行两套校时服务。仅在使用 Chrony 的主机上执行：

```bash
chronyc tracking
chronyc sources -v
```

确认 `Leap status` 为 `Normal`，且 `chronyc sources -v` 中有标记为 `^*` 的预期 NTP 源。

---

<a id="step-07"></a>

## 7. 关闭不必要服务

用 `systemctl list-units --type=service --state=running` 和 `systemctl list-sockets` 盘点运行中的服务与套接字。对候选单元先记录 `systemctl is-enabled`、`systemctl is-active` 和 `systemctl list-dependencies --reverse` 的结果，再按审批逐个停用；回退时恢复原有启用和运行状态。

### 操作步骤

以下以 `cups.service` 为例。确认没有依赖且不需要打印功能后才停用；若存在 `cups.socket` 等触发单元，也要检查。

```bash
systemctl is-enabled cups.service
systemctl is-active cups.service
systemctl list-dependencies --reverse cups.service
sudo systemctl disable --now cups.service
systemctl is-active cups.service
```

需恢复且原状态为启用并运行时，执行 `sudo systemctl enable --now cups.service`。

---

<a id="step-08"></a>

## 8. 用户与密码策略加固

仅为已审批的运维账号授权，不给业务账号授予 `sudo`。

```bash
sudo adduser opsuser
sudo adduser opsuser sudo
```

用 `id opsuser`、`sudo -l -U opsuser` 核对权限。按本地或集中身份策略核对密码期限（本地账号可用 `sudo chage -l opsuser`）；修改 PAM 前先备份并保留控制台，不对系统账号套用交互账号策略。

### 操作步骤

修改密码期限前先记录原值；下例只用于经批准的本地运维账号，不适用于集中身份账号。

```bash
sudo chage -l opsuser
sudo chage -M 90 -W 14 opsuser
sudo chage -l opsuser
sudo visudo -c
```

90 天和 14 天为示例。认证失败锁定按站点 PAM 策略部署，先在控制台测试正常登录及解锁，不直接覆盖公共 PAM 栈。

---

<a id="step-09"></a>

## 9. SSH 安全加固

在 `/etc/ssh/sshd_config.d/` 中维护站点 SSH 策略。确认公钥登录和 `sudo` 可用后，按策略配置 `PermitRootLogin no`、`PasswordAuthentication no`；如有基于键盘交互的 MFA，保留其认证链。备份原配置，执行 `sudo sshd -t`，再用 `sudo sshd -T`（涉及 `Match` 时用 `-C` 指定实际连接条件）确认生效值。运行 `sudo systemctl reload ssh.service` 后另开连接验证；失败时从原会话恢复配置并重新校验、加载。此流程不涉及变更 SSH 监听端口。

### 操作步骤

客户端先生成或选用已有密钥，部署到运维账号后从新会话测试。以下示例用实际地址替换 `app-01`。

```bash
ssh-keygen -t ed25519
ssh-copy-id opsuser@app-01
ssh -o PreferredAuthentications=publickey opsuser@app-01
```

在保留的管理会话中用 `sudo vim /etc/ssh/sshd_config.d/00-site.conf` 写入站点策略。用 `sshd -T` 核对包含顺序，再 reload；如 SSH 端口有变动，先验证 UFW、外层 ACL 和实际 socket 监听。

---

<a id="step-10"></a>

## 10. AppArmor 配置

Ubuntu 使用 AppArmor。用 `sudo aa-status` 核对加载和强制执行状态，有拒绝时先查 `sudo journalctl -k`，不要全局禁用。

### 操作步骤

查看已加载策略和内核拒绝日志。

```bash
sudo aa-status
sudo journalctl -k -b --grep=apparmor
```

需要定制时先备份具体 profile，再用 `sudo apparmor_parser -r /etc/apparmor.d/实际配置名` 加载。失败时恢复原文件并重新加载。

---

<a id="step-11"></a>

## 11. 主机防火墙基线（重要）

UFW 规则和回退按[基本操作手册](基本操作手册.md)执行，端口按[统一规划规范](服务器端口统一规划规范.md)开通；复核 `sudo ufw status verbose`。Docker 发布端口还须按 Docker 手册单独检查。

静态地址、DNS、双会话 SSH 验证、UFW 的安装前检查与回退，按[基本操作手册](基本操作手册.md)第 3 节执行。启用 UFW 前先放行真实管理网和 SSH 端口，不在唯一 SSH 连接中切换管理地址。

### 操作步骤

将源网段和端口改成现场值。先放行当前 SSH 管理入口，再根据站点策略启用；保留控制台。

```bash
sudo ufw status numbered
sudo ufw allow from 192.0.2.0/24 to any port 22 proto tcp
sudo ufw enable
sudo ufw status verbose
```

从批准和未批准来源分别验证。错加规则时用 `sudo ufw delete 实际编号` 删除该规则，再次检查编号和连接。

### 按站点策略关闭 UFW

关闭不是默认步骤。只有站点允许由安全组、外层防火墙或网络 ACL 接管访问控制，且已确认这些规则覆盖公网和内网访问时，才关闭 UFW。若 UFW 是唯一的入口限制，保持启用。关闭前先查看监听端口和当前规则：

```bash
sudo ss -lntup
sudo ufw status numbered
```

确认外层策略已生效并保留控制台，再执行：

```bash
sudo ufw disable
sudo ufw status verbose
```

应显示 `Status: inactive`，无需重启。这只说明 UFW 已关闭，不代表其他防火墙规则也已关闭。分别从批准和未批准的来源测试实际服务端口：批准来源应能连接，未批准来源应不可达。若发现意外暴露，先核对原规则允许当前 SSH 管理来源，再用 `sudo ufw enable` 恢复并复验。

---

<a id="step-12"></a>

## 12. fail2ban 防暴力破解

Fail2ban 仅在明确有需求时安装。在 `/etc/fail2ban/jail.d/` 添加站点配置，核对 `sshd` jail 的日志来源和管理网白名单；先运行 `sudo fail2ban-client -t`，加载后用 `sudo fail2ban-client status sshd` 核查。误封时从控制台解除对应地址的封禁并修正策略。

### 操作步骤

仅按需求启用。安装后在 `/etc/fail2ban/jail.d/sshd.local` 配置 `[sshd]`、`enabled = true`、`backend = systemd`，并设置实际端口和批准的管理来源白名单。

```bash
sudo apt install fail2ban python3-systemd
sudo vim /etc/fail2ban/jail.d/sshd.local
sudo fail2ban-client -t
sudo systemctl enable --now fail2ban
sudo fail2ban-client reload
sudo fail2ban-client status sshd
```

误封时从控制台用 `sudo fail2ban-client set sshd unbanip 实际地址` 解封。

---

<a id="step-13"></a>

## 13. /tmp 分区加固

检查：`findmnt -T /tmp`。

先区分普通目录与独立挂载，测试安装、升级和运行是否依赖执行权限；仅在独立挂载且完成验证后考虑 `nodev`、`nosuid`、`noexec`。备份挂载配置并保留控制台，失败时恢复原选项。

### 操作步骤

仅对已独立挂载并测试兼容性的 `/tmp` 操作。先核对权限、容量和当前挂载。

```bash
findmnt --mountpoint /tmp
ls -ld /tmp
df -h /tmp
sudo cp -a /etc/fstab /etc/fstab.before-tmp
sudo vim /etc/fstab
sudo findmnt --verify --verbose
```

在原挂载项合并批准的选项，不新增重复条目；维护窗口重启复验 `findmnt --mountpoint /tmp`，失败时恢复备份。

---

<a id="step-14"></a>

## 14. auditd 审计日志

有审计要求时在审批后安装 `sudo apt install auditd`，按站点规则放入 `/etc/audit/rules.d/`，用 `sudo augenrules --check` 检查是否需更新，经审核再 `sudo augenrules --load`，用 `sudo auditctl -l` 验证。设置日志容量、保留及远端归档。

### 操作步骤

示例审计 SSH 主配置变更。将 `-w /etc/ssh/sshd_config -p wa -k ssh_config` 写入站点规则文件；已有规则用编辑器合并。

```bash
sudo apt install auditd
sudo vim /etc/audit/rules.d/50-site.rules
sudo augenrules --check
sudo augenrules --load
sudo auditctl -l
sudo ausearch -k ssh_config -i
```

测试变更后核对事件。若审计配置已锁定，按变更窗口重启加载，不尝试解除锁定。

---

<a id="step-15"></a>

## 15. Swap 与内存管理

检查：`swapon --show`、`free -h`、`sysctl vm.swappiness`。

按内存压力及业务要求配置；不直接执行 `swapoff -a`。记录原有交换设备和设置，回退时恢复配置并确认目标交换设备已启用。

### 操作步骤

示例只调整换页倾向，不关闭交换设备。先记录原值。

```bash
swapon --show
free -h
sysctl vm.swappiness
sudo sysctl -w vm.swappiness=10
```

业务验证通过后，将 `vm.swappiness = 10` 写入站点 sysctl 文件。失败时恢复记录的值，并还原持久配置。

---

<a id="step-16"></a>

## 16. Transparent Huge Pages (THP) 配置

检查：`cat /sys/kernel/mm/transparent_hugepage/enabled`。

按业务要求测试 `always`、`madvise` 或 `never`；需要持久化时按主机引导方式配置 `transparent_hugepage=`，重启后核对方括号中的值。回退时移除站点改动并重新生成相应引导配置。

### 操作步骤

应用确认需要关闭 THP 时，先记录旧值，在测试主机临时验证。部署 Redis 的主机应在 Redis 启动前将宿主机 THP 设为 `never`，容器部署也一样。

```bash
cat /sys/kernel/mm/transparent_hugepage/enabled
printf '%s
' never | sudo tee /sys/kernel/mm/transparent_hugepage/enabled
cat /sys/kernel/mm/transparent_hugepage/enabled
```

验证通过后，GRUB 主机在备份后将 `transparent_hugepage=never` 合并入 `/etc/default/grub` 的内核参数，运行 `sudo update-grub`。重启复验；回退时恢复旧参数并重新生成配置。

---

<a id="step-17"></a>

## 17. 挂载参数优化（重要）

检查：`lsblk -f`、`findmnt -T /data`。

按[新增数据盘教程](新增数据盘挂载教程.md)或 [LVM 教程](LVM数据盘配置教程.md)实施。修改前备份 `/etc/fstab`，用 `sudo findmnt --verify --verbose` 检查；失败时还原文件并核对实际挂载。

服务按需配置 `RequiresMountsFor=/data`。不要给 ext4 使用 `uid=` 或 `gid=` 挂载选项。

### 操作步骤

确认数据盘设备和 UUID，再按数据盘或 LVM 专题执行。说明：`findmnt -T /data` 可能返回系统盘，以下命令要求 `/data` 真正是挂载点。

```bash
lsblk -f
sudo blkid
sudo findmnt --verify --verbose
findmnt --mountpoint /data
```

验收必须核对预期设备、文件系统、挂载选项和服务用户的读写权限。

---

<a id="step-18"></a>

## 18. 磁盘 I/O 调度器配置

检查：`lsblk -o NAME,TYPE,ROTA,SCHED`。

按实际块设备和其支持的调度器测试。确认收益后才按设备匹配编写持久化 udev 规则；回退时移除规则并恢复原调度器。

### 操作步骤

将 `sdb` 改成承载数据卷的实际块设备。只有列表中存在 `mq-deadline` 且业务验证需要时才调整。

```bash
cat /sys/block/sdb/queue/scheduler
printf '%s
' mq-deadline | sudo tee /sys/block/sdb/queue/scheduler
cat /sys/block/sdb/queue/scheduler
```

持久化按实际设备标识写 udev 规则，不能仅靠容易变化的设备名。失败时写回旧调度器并撤销该规则。

---

<a id="step-19"></a>

## 19. 内核参数优化 (sysctl)

持久内核参数用 `/etc/sysctl.d/`，先用 `sysctl` 记录旧值，再用 `sudo sysctl -p /etc/sysctl.d/具体文件.conf` 应用并逐项复核。

### 操作步骤

每项先记录原值，示例为 backlog 调整。仅写入经确认的键值，不覆盖其他 sysctl 文件。

```bash
sysctl net.core.somaxconn
sudo vim /etc/sysctl.d/90-site.conf
sudo sysctl -p /etc/sysctl.d/90-site.conf
sysctl net.core.somaxconn
```

在文件中填写如 `net.core.somaxconn = 4096`。失败时恢复旧文件，也要把运行值写回旧值。

---

<a id="step-20"></a>

## 20. 文件句柄数限制（重要）

全局统一设置 soft（当前限制）和 hard（可提高的上限）。以下以两者均为 `65536` 为例，按主机基线填写。已有同名配置先备份，再更新对应条目。

### systemd 系统服务

```bash
sudo mkdir -p /etc/systemd/system.conf.d
sudo vim /etc/systemd/system.conf.d/90-nofile.conf
```

写入：

```ini
[Manager]
DefaultLimitNOFILE=65536:65536
```

保存后使全局默认值生效：

```bash
sudo systemctl daemon-reexec
```

已运行的服务在下次启动后才使用新默认值。维护窗口重启主机或相应服务后，检查实际进程：

```bash
sudo grep -E '^Limit|^Max open files' /proc/实际PID/limits
```

`Max open files` 的 `Soft Limit` 和 `Hard Limit` 应均为 `65536`。如不符，先检查该服务是否已有显式 `LimitNOFILE=`；显式设置优先于全局默认值。

### SSH 等 PAM 登录会话

```bash
sudo vim /etc/security/limits.d/90-nofile.conf
```

写入：

```text
* soft nofile 65536
* hard nofile 65536
```

保存后重新建立普通用户的 SSH 会话，然后执行 `ulimit -Sn` 和 `ulimit -Hn`，两条都应输出 `65536`。旧会话不会变化；上述通配规则不适用于 `root`，也不用于验证 systemd 服务。

---

<a id="step-21"></a>

## 21. 网络接口优化

检查：`ip -s link`、`sudo ethtool -k 接口名`。

`接口名` 替换为实际网卡。只在有丢包、吞吐或延迟证据时调整 MTU、队列或 offload；先验证临时变更，再按实际网络管理方式持久化，回退时恢复原值。

### 操作步骤

把 `enp1s0` 替换为实际接口。接口参数先看驱动支持；调整安排在维护窗口。

```bash
ip -s link show enp1s0
sudo ethtool -k enp1s0
sudo ethtool -g enp1s0
```

只调整已定位的问题；先记下旧值，再用 `ethtool -K` 或 `ethtool -G` 按实际选项测试，复核丢包、延迟和连通性。

---

<a id="step-22"></a>

## 22. SysRq 紧急调试开关

检查：`sysctl kernel.sysrq`。

按安全与故障恢复策略选择允许操作的掩码，用站点 sysctl 文件持久化；回退时恢复原文件和运行值。

### 操作步骤

先读当前值；仅按站点批准的掩码调整，不在生产主机用强制重启测试。

```bash
sysctl kernel.sysrq
sudo vim /etc/sysctl.d/91-sysrq.conf
sudo sysctl -p /etc/sysctl.d/91-sysrq.conf
sysctl kernel.sysrq
```

文件写入批准的 `kernel.sysrq` 值；失败时撤销配置并恢复旧值。

---

<a id="step-23"></a>

## 23. JDK 安装与环境变量设置（重要）

先用 `apt-cache policy openjdk-17-jdk` 核对版本，再执行 `sudo apt install openjdk-17-jdk`，用 `java -version` 验证。

### 使用归档包安装 JDK

APT 和归档包两种方式任选其一。新项目可选 JDK 21 LTS；存量应用按已验证的 JDK 大版本部署，不直接升级。以下以 Eclipse Adoptium Temurin JDK 21 为例，从[官方发布页](https://adoptium.net/temurin/releases/?version=21)下载 Linux HotSpot JDK 归档包和对应的 SHA-256 校验文件。`dpkg --print-architecture` 输出 `amd64` 时下载 `x64` 包，输出 `arm64` 时下载 `aarch64` 包。离线主机先在联网机下载，再传入本机并校验。

在存放安装包的目录中操作。以下文件名和解压目录是示例；按实际下载的版本替换。先确认 `/data` 已按第 17 节完成挂载，再创建安装目录。

1. 在安装包所在目录校验文件。确认校验结果显示 `OK`；失败就停止。

   ```bash
   sha256sum -c OpenJDK21U-jdk_x64_linux_hotspot_21.0.11_10.tar.gz.sha256.txt
   ```

2. 用普通用户在存放安装包的目录解压。若该目录已有同名解压目录，先换一个干净目录，不要覆盖。

   ```bash
   tar -xzf OpenJDK21U-jdk_x64_linux_hotspot_21.0.11_10.tar.gz
   ls -ld jdk-21.0.11+10
   ```

3. 确认 `/data` 已按第 17 节挂载，且 `/data/module/jdk-21.0.11+10` 不存在（包括同名软链接）。再移动目录、设置权限并验证版本。

   ```bash
   sudo mkdir -p /data/module
   sudo mv -T jdk-21.0.11+10 /data/module/jdk-21.0.11+10
   sudo chown -Rh root:root /data/module/jdk-21.0.11+10
   sudo chmod -R go-w /data/module/jdk-21.0.11+10
   /data/module/jdk-21.0.11+10/bin/java -version
   /data/module/jdk-21.0.11+10/bin/javac -version
   ```

首次安装时，在 `/data/module/jdk21` 尚不存在的情况下建立稳定入口：

```bash
sudo ln -sT /data/module/jdk-21.0.11+10 /data/module/jdk21
readlink -f /data/module/jdk21
/data/module/jdk21/bin/java -version
```

升级时先将新归档包解压安装到独立目录并验证，不覆盖旧版本。记录 `readlink -f /data/module/jdk21` 的旧目标；确认入口确实是符号链接后，用 `sudo ln -sfnT 新版本的绝对路径 /data/module/jdk21` 切换。需要回退时用同一命令切回记录的旧目标。依赖该入口的服务须在维护窗口重启和复验，不能用当前终端的 `java -version` 替代服务验证。

### 团队统一环境变量

团队自定义的登录 Shell 环境变量统一维护在 `/etc/profile.d/myenv.sh`。JDK、MySQL、Redis 等组件需要设置 `*_HOME` 或扩展 `PATH` 时，在同一个文件中追加；不要为每个组件单独创建脚本，也不要覆盖已有配置。通过 APT 安装且命令已在 `PATH` 中的工具，不必重复配置。

```bash
sudo touch /etc/profile.d/myenv.sh
sudo chown root:root /etc/profile.d/myenv.sh
sudo chmod 644 /etc/profile.d/myenv.sh
sudo vim /etc/profile.d/myenv.sh
```

例如，手动安装 JDK 时可按下面的格式配置，把路径替换为本机实际的 JDK 目录。先确认 `$JAVA_HOME/bin/java` 对应的文件存在；如果已经配置过 JDK，更新原有配置，不要另加一份。

```sh
export JAVA_HOME=/data/module/jdk21
export PATH="$JAVA_HOME/bin:$PATH"
```

保存后先用 `sh -n /etc/profile.d/myenv.sh` 检查语法；检查通过后，在当前 Bash 会话运行 `source /etc/profile.d/myenv.sh`，再用 `printenv JAVA_HOME`、`command -v java` 和 `java -version` 核对实际生效的配置。新开的登录 Bash 会话会通过 `/etc/profile` 加载该文件。文件对所有用户可读，不要存放口令或令牌。systemd 服务不会自动加载该文件，服务变量应通过对应 unit 的 `Environment=` 或 `EnvironmentFile=` 单独配置。

---

<a id="step-24"></a>

## 24. Maven 安装与环境变量设置

先完成第 23 节并验证 `java -version`。APT 和归档包安装任选其一。选择 APT 时，先用 `apt-cache policy maven` 核对版本，再执行 `sudo apt install maven`，用 `mvn -version` 检查 Maven 和实际使用的 Java。

### 使用归档包安装 Maven

从 [Apache Maven 下载页](https://maven.apache.org/download.cgi)下载二进制 `.tar.gz` 和对应 `.sha512`。以下用 `3.9.16` 举例，按实际下载版本替换。在存放归档包的目录执行：

1. 在安装包所在目录校验文件。将输出的 SHA-512 与官方 `.sha512` 文件内容比对；不一致就停止。

   ```bash
   sha512sum apache-maven-3.9.16-bin.tar.gz
   ```

2. 用普通用户在存放安装包的目录解压。若该目录已有同名解压目录，先换一个干净目录，不要覆盖。

   ```bash
   tar -xzf apache-maven-3.9.16-bin.tar.gz
   ls -ld apache-maven-3.9.16
   ```

3. 确认 `/data` 已按第 17 节挂载，且 `/data/module/apache-maven-3.9.16` 不存在（包括同名软链接）。再移动目录、设置权限并验证版本。

   ```bash
   sudo mkdir -p /data/module
   sudo mv -T apache-maven-3.9.16 /data/module/apache-maven-3.9.16
   sudo chown -Rh root:root /data/module/apache-maven-3.9.16
   sudo chmod -R go-w /data/module/apache-maven-3.9.16
   /data/module/apache-maven-3.9.16/bin/mvn -version
   ```

首次安装时建立入口，再按第 23 节用 `sudo vim /etc/profile.d/myenv.sh` 追加环境变量，不另建脚本。Maven 3.9 不需要设置 `M2_HOME`。

```bash
sudo ln -sT /data/module/apache-maven-3.9.16 /data/module/maven
```

```sh
export MAVEN_HOME=/data/module/maven
export PATH="$MAVEN_HOME/bin:$PATH"
```

```bash
sh -n /etc/profile.d/myenv.sh && source /etc/profile.d/myenv.sh
printenv MAVEN_HOME
command -v mvn
readlink -f "$(command -v mvn)"
mvn -version
```

### 配置 Maven Central 镜像

企业已接入 Nexus 或 Artifactory 时优先用企业仓库。国内无企业仓库时，可用阿里云公共镜像代理 Central，避免覆盖项目声明的专用仓库。归档包安装修改 `/data/module/maven/conf/settings.xml`；APT 安装修改 `/etc/maven/settings.xml`。以下以归档包为例：

```bash
settings=/data/module/maven/conf/settings.xml
sudo cp -a -- "$settings" "$settings.bak.$(date +%Y%m%d-%H%M%S)"
sudo vim "$settings"
sudo chown root:root "$settings"
sudo chmod 644 "$settings"
```

在现有 `<mirrors>` 中合并以下条目，不覆盖已有 `<servers>`、`<profiles>` 或企业仓库配置。若已有匹配 Central 的镜像，先核对并修改现有条目，不要重复添加。

```xml
<mirror>
  <id>aliyun-public</id>
  <name>Aliyun Maven Public Mirror</name>
  <url>https://maven.aliyun.com/repository/public</url>
  <mirrorOf>central</mirrorOf>
</mirror>
```

在测试项目中运行 `mvn help:effective-settings` 核对镜像，并执行项目构建验证依赖分辨及下载；必要时通过 `-Dmaven.repo.local="$(mktemp -d)"` 使用空缓存验证。不要将有效配置输出公开。单个仓库只命中一个镜像，镜像故障不会自动回退 Central；需要回退时恢复备份并重新构建。

升级归档版时，解压到新目录，迁移已审核的 `settings.xml` 并用新版本验证。记录 `readlink -f /data/module/maven` 的旧目标，确认入口为符号链接后用 `sudo ln -sfnT 新版本的绝对路径 /data/module/maven` 切换；失败时切回旧目标并复验 `mvn -version` 与构建。

---

<a id="step-25"></a>

## 25. 常用诊断工具安装（重要）

诊断时优先使用已安装的 `ip`、`ss`、`vmstat`；需要 I/O、DNS 或网卡排查时使用 `iostat -xz 1`、`dig` 和 `ethtool`（按需从 APT 安装 `ethtool`）。

### 操作步骤

按需安装诊断工具。

```bash
sudo apt install sysstat iotop iftop traceroute tcpdump
sar -u 1 3
iostat -xz 1 3
systemctl list-timers --all 'sysstat*'
```

即时采样不代表历史采集已启用。需留存时核对定时器、历史文件和磁盘容量。

---

<a id="step-26"></a>

## 26. Docker 安装与配置

仅容器主机需要，按 [Docker 手册](Docker生产级安装配置运维手册.md)配置并核对发布端口。

---

<a id="step-27"></a>

## 27. 日志配置（重要）

### 27.1 journald：系统日志

已有同名配置先备份。创建或编辑站点配置：

```bash
sudo mkdir -p /etc/systemd/journald.conf.d
sudo vim /etc/systemd/journald.conf.d/90-site.conf
```

写入以下内容；`1G` 按系统盘预算调整。

```ini
[Journal]
Storage=persistent
SystemMaxUse=1G
```

保存后核对配置并重启 journald，无需重启主机：

```bash
systemd-analyze cat-config systemd/journald.conf
sudo systemctl restart systemd-journald
systemctl is-active systemd-journald
sudo journalctl --disk-usage
sudo journalctl --list-boots
```

服务应显示 `active`，日志占用应符合预算。下次计划重启后，用 `sudo journalctl -b -1 -n 20` 验证能读到上一次启动的日志。

### 27.2 logrotate：文件日志

先确认系统已有的规则和轮转定时器。组件装好后，根据实际日志路径，在 `/etc/logrotate.d/` 新建或更新对应规则。已有规则先备份，不给同一个文件重复配置。按需设置 `daily`、`rotate`、`compress`，并按组件手册配置轮转后重开日志的方式。

```bash
ls /etc/logrotate.d/
systemctl list-timers --all logrotate.timer
sudo logrotate -d /etc/logrotate.conf
```

`-d` 只预演，不会实际轮转。配置保存后无需重启服务，定时任务下次运行时会读取规则。确认定时器有下次运行时间、预演无报错；首次实际轮转后，确认旧日志已归档、新日志仍在写入。

Docker 容器日志按 [Docker 手册](Docker生产级安装配置运维手册.md)配置，不直接轮转 Docker 管理的日志文件。MySQL binlog、Redis AOF/RDB 和 TDengine WAL 不归 logrotate 管。本机轮转不代替远端归档。

---

<a id="step-28"></a>

## 28. Core Dump 配置

检查：`sysctl kernel.core_pattern`、`systemctl show 服务名 -p LimitCORE`。

先确认实际转储处理器；按服务决定是否允许转储、存放路径和保留周期。需调整时用服务 drop-in 设置 `LimitCORE=`，重启服务复核；回退时仅移除本次 drop-in。

转储可能含密钥，限制访问并设置磁盘配额与保留期限。

### 操作步骤

只给需要排障的服务临时启用，先确认实际转储处理器及权限。

```bash
sysctl kernel.core_pattern
systemctl show 实际服务名 -p LimitCORE
sudo systemctl edit 实际服务名
```

在 `[Service]` 写入经批准的 `LimitCORE=`，重启并在隔离环境验证落盘和权限；排障后撤销该 drop-in 并清理敏感转储。

---

<a id="appendix"></a>

## 附录：配置文件变更清单

按实际变更记录文件、原值、备份、验证结果及回退人，不要求每台主机都创建下列文件。

| 范围 | 可能变更的配置 |
| --- | --- |
| 软件源与环境 | `/etc/apt/sources.list.d/ubuntu.sources`、`/etc/profile.d/myenv.sh` |
| 主机与网络 | `/etc/hostname`、`/etc/hosts`、`/etc/netplan/` 或实际使用的网络配置、时间同步服务配置 |
| 访问和审计 | `/etc/ssh/sshd_config.d/`、`/etc/ufw/`、`/etc/fail2ban/jail.d/`、`/etc/audit/rules.d/` |
| 存储与运行参数 | `/etc/fstab`、`/etc/sysctl.d/`、`/etc/udev/rules.d/`、相关服务的 systemd drop-in |
| 日志与容器 | `/etc/systemd/journald.conf.d/`、`/etc/docker/daemon.json`（如适用） |

回退时逐项恢复本次变更，不把 旧主机的 `/etc` 整体覆盖到 Ubuntu。

### 重启复验

维护窗口重启后逐项确认：

- 时间同步正常，SSH 可从真实管理网访问，运维账号可执行授权操作。
- `systemctl --failed` 无新增失败项，`sudo ss -lntup` 的监听符合预期。
- `sudo findmnt --verify --verbose` 无配置错误，`findmnt -T /data` 显示预期的数据盘，不能仅凭目录存在判断挂载成功。
- 应用探针、监控、日志与审计采集均正常。
