# MySQL 8.4 单体生产级配置部署手册

> **Author:** 王有政
> **日期:** 2026-07-15<br>
> **适用系统:** Ubuntu 24.04 (x86_64)
> **MySQL 版本:** MySQL Community Server 8.4 LTS
> **文档定位:** 单体 MySQL 8.4 生产级部署与参数配置。主从复制、MGR、备份平台、跨机房容灾请拆分为独立文档维护。

---

> 以下主机管理命令由授权管理员在 `sudo -i` 后逐条执行。编译和归档解压使用普通用户；修改现有配置前先备份。

## 目录

1. [适用范围与部署原则](#1-适用范围与部署原则)
2. [部署前检查](#2-部署前检查)
3. [系统依赖与环境准备](#3-系统依赖与环境准备)
4. [安装 MySQL 8.4](#4-安装-mysql-84)
5. [目录、用户与权限](#5-目录用户与权限)
6. [MySQL 生产参数配置](#6-mysql-生产参数配置)
7. [初始化数据库](#7-初始化数据库)
8. [systemd 服务配置](#8-systemd-服务配置)
9. [启动与安全加固](#9-启动与安全加固)
10. [网络边界与访问控制](#10-网络边界与访问控制)
11. [变更与回滚建议](#11-变更与回滚建议)

## 1. 适用范围与部署原则

本文用于部署 **单体 MySQL 8.4 LTS**，适用于以下场景：

- 中小规模业务的单机数据库；
- 开发、测试、预生产环境；
- 生产环境中暂不具备高可用条件，但需要规范化部署的数据库；
- 后续作为主从复制、MGR 或备份恢复体系的基础节点模板。

本文不覆盖以下内容：

- 主从复制；
- 半同步复制；
- MySQL Group Replication；
- InnoDB Cluster；
- 跨机房容灾；
- 备份平台建设。

生产级单体 MySQL 必须遵循以下原则：

1. MySQL 进程不得使用 `root` 用户运行；
2. 数据目录、日志目录、临时目录必须与程序二进制目录分开管理，统一收敛到 MySQL 实例目录下；
3. 数据盘建议独立挂载到 `/data`，禁止与系统盘混用承载高负载生产库；
4. MySQL 端口不得直接暴露到公网，必须由外层防火墙、安全组、VPN、堡垒机或统一网络策略保护；
5. 禁止使用 MySQL 默认端口 `3306`，必须遵循《服务器端口统一规划规范.md》，默认使用 `13300 ~ 13399` 端口段，单体标准端口为 `13306`；
6. 远程 `root` 登录必须配合防火墙、安全组、强密码和审计措施使用；
7. 应使用独立业务账号，并按最小权限授权；
8. 必须开启 binlog，为误操作恢复、审计和后续复制预留能力；
9. 必须配置慢查询日志；
10. 必须设置合理的连接数、内存、redo、临时表和日志保留参数；
11. 必须由 systemd 托管并设置开机自启；
12. 必须限制访问来源 IP；
13. 必须完成启动验证、安全验证、参数验证和基础读写验证。

> 重要说明：本文面向 Ubuntu 24.04，默认使用官方 Generic 归档安装。

---

## 2. 部署前检查

### 2.1 服务器资源建议


| 资源   | 最低要求       | 生产建议                |
| ---- | ---------- | ------------------- |
| CPU  | 4 核        | 8 核及以上              |
| 内存   | 8 GB       | 16 GB 及以上           |
| 系统盘  | 50 GB SSD  | 100 GB SSD          |
| 数据盘  | 100 GB SSD | 独立 SSD/NVMe，按业务容量规划 |
| 文件系统 | xfs/ext4   | xfs                 |
| 网络   | 千兆内网       | 万兆内网                |
| 时间同步 | 必须启用       | chrony              |


检查基础信息：

```bash
cat /etc/os-release
uname -r
hostnamectl
lscpu
free -h
lsblk
blkid
df -hT
ip addr
systemctl status chronyd --no-pager
```

### 2.2 glibc 版本检查

确认主机满足本手册示例包的 glibc 和架构要求；不要更换系统 glibc。

```bash
ldd --version | head -1
dpkg-query -W libc6
```

- 第一行看 glibc 版本：输出末尾应为 `2.28` 或更高。示例 `ldd (Ubuntu GLIBC 2.39-0ubuntu8.12) 2.39`，符合要求。
- 第二行看 `libc6` 的架构与版本：示例 `libc6:amd64  2.39-0ubuntu8.12`，`amd64` 对应下载页的 `x86, 64-bit`。如果输出未显示架构，执行 `dpkg --print-architecture`，应返回 `amd64`。

两项通过即可选用第 4 节的包；解压后仍须做运行库检查。

### 2.3 确认是否存在 MariaDB 或旧 MySQL

Ubuntu 主机可能已有 MariaDB 或 MySQL 服务。安装前必须确认是否存在历史数据，禁止直接删除未知实例。

```bash
dpkg -l | grep -Ei 'mariadb|mysql|percona'
systemctl list-unit-files | grep -Ei 'mariadb|mysql|mysqld'
ps -ef | grep -E '[m]ysqld|[m]ariadbd'
ss -lntp | grep ':13306'
```

如果存在旧实例，先确认以下内容：

- 是否仍在承载业务；
- 数据目录位置；
- 是否已有备份；
- 是否需要迁移或保留配置；
- 是否允许停机。

---

## 3. 系统依赖与环境准备

### 3.1 系统初始化要求

安装 MySQL 前，服务器必须已完成 `Ubuntu24.04生产环境初始化手册.md` 中的系统初始化配置，至少包括：

- 数据盘独立挂载到 `/data`，并完成挂载参数优化；
- Swap 与内存管理策略；
- Transparent Huge Pages 关闭；
- 内核参数优化；
- 文件句柄数限制；
- 磁盘 I/O 调度器配置；
- 时间同步和基础安全加固。

MySQL 部署手册只维护 MySQL 软件安装、实例目录、MySQL 参数和服务托管配置，不重复维护操作系统级参数。

### 3.2 安装 MySQL 运行依赖

Generic 二进制包不负责安装系统依赖，需要手动确认依赖齐全。

```bash
apt update
apt install lsof net-tools tar xz-utils libaio1t64 libnuma1 libncurses6 libtinfo6 libssl3t64 openssl perl libjson-perl
```

解压后运行第 4 节的 `ldd` 检查。特别注意：Noble 的 `libaio1t64` 不保证提供旧二进制要求的 `libaio.so.1`；若有 `not found`，不要继续初始化；本手册示例包所需的旧库按第 4.5.1 节处理，不手工伪造库软链接。

### 3.3 创建数据目录规划

本文采用以下目录规划：


| 类型          | 路径                               | 说明                             |
| ----------- | -------------------------------- | ------------------------------ |
| 配置文件        | `/data/module/mysql/conf/my.cnf` | MySQL 主配置文件                    |
| 数据目录        | `/data/module/mysql/data`        | InnoDB 数据文件与系统表空间              |
| binlog 目录   | `/data/module/mysql/binlog`      | 二进制日志                          |
| relaylog 目录 | `/data/module/mysql/relaylog`    | 后续复制预留                         |
| undo 目录     | `/data/module/mysql/undo`        | undo tablespace                |
| 临时目录        | `/data/module/mysql/tmp`         | MySQL 临时文件                     |
| 日志目录        | `/data/module/mysql/logs`        | error log、slow log、general log |
| socket 目录   | `/data/module/mysql/run`         | socket 与 pid 文件                |
| 备份目录        | `/data/module/mysql/backup`      | 本机临时备份落盘目录                     |


第 4 节建立 `/data/module/mysql` 软链接后，再按第 5 节创建实例目录。

`/data/module/mysql/run` 为运行时目录，本文统一放在 MySQL 实例根目录下，便于单应用维护和巡检。

### 3.4 确认数据盘挂载

生产环境建议将 `/data` 挂载到独立数据盘，并使用 `xfs` 文件系统。挂载和 I/O 调度器配置应在 `Ubuntu24.04生产环境初始化手册.md` 中完成，本文只做确认。

```bash
df -hT /data
findmnt /data
```

> 注意：如果 `/data` 未挂载到独立数据盘，应先完成系统初始化和数据盘挂载，再继续部署 MySQL。

---

## 4. 安装 MySQL 8.4

### 4.1 获取 Generic 二进制安装包

在有外网的办公机、跳板机或制品构建机上下载 MySQL 8.4 Linux Generic 二进制包，然后上传到公司制品库或目标服务器。

在 [MySQL 官方下载页](https://dev.mysql.com/downloads/mysql/) 选择 `8.4.13.1 LTS` → `Linux - Generic` → `Linux - Generic (glibc 2.28) (x86, 64-bit), Compressed TAR Archive`（完整包）。下载 `mysql-8.4.13.1-linux-glibc2.28-x86_64.tar.xz` 及对应的 `Signature`，不要选 DEB Bundle、ARM 或 Test Suite。

目标服务器标准存放目录：

```bash
mkdir -p /data/module
cd /data/module
```

如需使用 `rz` 上传：

```bash
rz -be
```

上传后的文件示例：

```text
/data/module/mysql-8.4.13.1-linux-glibc2.28-x86_64.tar.xz
/data/module/mysql-8.4.13.1-linux-glibc2.28-x86_64.tar.xz.sha256
```

> 说明：本文按团队当前使用的 `8.4.13.1` 编写。生产环境不要使用来源不明的第三方重打包版本。

### 4.2 校验安装包

如果有 `.sha256` 文件，使用以下命令校验：

```bash
cd /data/module
sha256sum -c mysql-8.4.13.1-linux-glibc2.28-x86_64.tar.xz.sha256
```

如果制品库只提供 SHA256 字符串，则使用以下方式比对：

```bash
sha256sum mysql-8.4.13.1-linux-glibc2.28-x86_64.tar.xz
```

校验通过后再继续安装。校验值应登记到部署记录或资产台账中。

### 4.3 解压到标准目录

解压安装包：

```bash
cd /data/module
tar -xJvf mysql-8.4.13.1-linux-glibc2.28-x86_64.tar.xz -C /data/module/
```

创建稳定软链接：

```bash
cd /data/module
# 首次安装：mysql 必须不存在；已有入口不要覆盖
ln -sT mysql-8.4.13.1-linux-glibc2.28-x86_64 mysql
```

如果提示「文件已存在」，先用 `ls -ld /data/module/mysql` 和 `readlink /data/module/mysql` 检查现有入口。只有确认它是旧版本软链接（断链也可以），且没有使用该入口的运行实例或待升级数据时，才替换：

```bash
cd /data/module
ln -sfnT mysql-8.4.13.1-linux-glibc2.28-x86_64 mysql
readlink -f mysql
```

输出应为 `/data/module/mysql-8.4.13.1-linux-glibc2.28-x86_64`。这只替换软链接，不删除旧目录。如果入口是实际文件或目录，先停下核对；已有数据库按第 11 节升级流程处理。

确认目录：

```bash
ls -ld /data/module/mysql-8.4.13.1-linux-glibc2.28-x86_64 /data/module/mysql
ls -l /data/module/mysql/bin/mysql /data/module/mysql/bin/mysqld
```

### 4.4 配置环境变量

团队统一将自定义环境变量维护在 `/etc/profile.d/myenv.sh`，不要为 MySQL 单独创建 `/etc/profile.d/mysql.sh`。

编辑统一环境变量文件：

```bash
vim /etc/profile.d/myenv.sh
```

追加以下内容：

```bash
# MYSQL_HOME：MySQL 当前版本软链接目录，统一指向 /data/module/mysql，升级时只切换软链接
export MYSQL_HOME=/data/module/mysql

# PATH：将 MySQL 客户端和服务端命令加入命令搜索路径，便于直接执行 mysql、mysqld、mysqladmin 等命令
export PATH=$MYSQL_HOME/bin:$PATH
```

保存后加载生效：

```bash
chmod 644 /etc/profile.d/myenv.sh
source /etc/profile.d/myenv.sh
```

验证版本：

```bash
mysql --version
mysqld --version
which mysql
which mysqld
```

期望 `which mysql` 和 `which mysqld` 指向 `/data/module/mysql/bin/`。

### 4.5 检查动态库依赖

先清除本次命令继承的 `LD_LIBRARY_PATH`，检查新版能否使用系统库。

```bash
env -u LD_LIBRARY_PATH ldd /data/module/mysql/bin/mysqld
env -u LD_LIBRARY_PATH ldd /data/module/mysql/bin/mysql
```

如果有 `not found`，按第 4.5.1 节处理。两条均通过时，执行以下命令确认服务端和客户端都能输出 `8.4.13` 系列版本（归档文件名为 `8.4.13.1`），再继续配置。

```bash
env -u LD_LIBRARY_PATH /data/module/mysql/bin/mysqld --version
env -u LD_LIBRARY_PATH /data/module/mysql/bin/mysql --version
```

#### 4.5.1 Ubuntu 24.04 缺库处理

若 `mysql --version` 正常，但 `mysqld` 报 `libaio.so.1` 找不到，**只处理 `libaio1`**。只有客户端实际报缺 `libncurses.so.5` 或 `libtinfo.so.5` 时，才另外处理这两个库。

**1. 准备下载包。** 在下表的镜像目录按文件名下载 Jammy `amd64` 包，核对对应的 SHA-256。先创建上传目录：

```bash
sudo mkdir -p /data/module/mysql/mysql-compat
```

将 `.deb` 放入该目录。若 SSH 账号无法直接上传到这里，先传到自己的家目录，再用 `sudo cp` 复制到此目录。已上传到其他位置时，也可直接在下列命令中使用包的实际绝对路径。

| 缺少的库 | 镜像目录 | 下载文件 |
| --- | --- | --- |
| `libaio.so.1` | [libaio](https://mirrors.aliyun.com/ubuntu/pool/main/liba/libaio/) | `libaio1_0.3.112-13build1_amd64.deb` |
| `libncurses.so.5` | [ncurses](https://mirrors.aliyun.com/ubuntu/pool/universe/n/ncurses/) | `libncurses5_6.3-2ubuntu0.4_amd64.deb` |
| `libtinfo.so.5` | [ncurses](https://mirrors.aliyun.com/ubuntu/pool/universe/n/ncurses/) | `libtinfo5_6.3-2ubuntu0.4_amd64.deb` |

**2. 按缺库结果处理。** `mysqld` 缺 `libaio.so.1` 时，方式 A 和 B 任选其一。只有客户端缺库时，直接执行方式 B 的客户端补库命令。包在其他位置时，替换为实际绝对路径。

**方式 A：直接安装到系统。** 先模拟安装：

```bash
sudo apt install --simulate /data/module/mysql/mysql-compat/libaio1_0.3.112-13build1_amd64.deb
```

模拟结果仅新增 `libaio1`，其他软件包没有升级、降级或移除，且站点允许使用 Jammy 兼容包时，再执行：

```bash
sudo apt install /data/module/mysql/mysql-compat/libaio1_0.3.112-13build1_amd64.deb
```

有依赖冲突或涉及其他软件包时，改用方式 B。保持 Ubuntu 24.04 的 APT 源配置。

**方式 B：只给 MySQL 解包。** 目标目录已有内容时，先核对版本。创建兼容库目录：

```bash
sudo install -d -o root -g root -m 0755 /data/module/mysql-compat
```

服务端缺 `libaio.so.1` 时执行：

```bash
sudo dpkg-deb -x /data/module/mysql/mysql-compat/libaio1_0.3.112-13build1_amd64.deb /data/module/mysql-compat
find /data/module/mysql-compat -name 'libaio.so.1' -ls
```

`find` 应列出 `libaio.so.1`。客户端缺 `libncurses.so.5` 或 `libtinfo.so.5` 时，解包同一完整版本的两个客户端库：

```bash
sudo dpkg-deb -x /data/module/mysql/mysql-compat/libncurses5_6.3-2ubuntu0.4_amd64.deb /data/module/mysql-compat
sudo dpkg-deb -x /data/module/mysql/mysql-compat/libtinfo5_6.3-2ubuntu0.4_amd64.deb /data/module/mysql-compat
```

**3. 验证服务端和客户端。** 使用方式 A 时，先按第 4.5 节重跑两条 `ldd` 和两条 `--version`。如果仅客户端仍缺 `libncurses.so.5` 或 `libtinfo.so.5`，按方式 B 只解包配套的两个客户端库，服务端继续使用系统库。

需要隔离库时，先在当前会话设置：

```bash
MYSQL_COMPAT_LIBS=/data/module/mysql-compat/lib/x86_64-linux-gnu:/data/module/mysql-compat/usr/lib/x86_64-linux-gnu
```

服务端使用隔离库时，执行：

```bash
LD_LIBRARY_PATH="$MYSQL_COMPAT_LIBS" ldd /data/module/mysql/bin/mysqld
LD_LIBRARY_PATH="$MYSQL_COMPAT_LIBS" /data/module/mysql/bin/mysqld --version
```

客户端使用隔离库时，执行：

```bash
LD_LIBRARY_PATH="$MYSQL_COMPAT_LIBS" ldd /data/module/mysql/bin/mysql
LD_LIBRARY_PATH="$MYSQL_COMPAT_LIBS" /data/module/mysql/bin/mysql --version
```

两个程序都须通过验收：`ldd` 无 `not found`，版本命令正常输出 `8.4.13` 系列版本。只给使用隔离库的程序加此前缀，勿写入全局 `myenv.sh`。服务端仅在使用隔离库时才按第 6–8 节补库路径；客户端若使用隔离库，后续执行 `mysql` 和 `mysqladmin` 时也带上该前缀。上线前验证初始化、启动和连接，并跟踪所用兼容库的安全更新。

### 4.6 清理默认 MariaDB 干扰

如果系统中存在 MariaDB 包，需要谨慎处理。仅在确认没有历史业务后执行卸载。

```bash
dpkg -l | grep -Ei 'mariadb|mysql|percona'
```

确认可删除后：

```bash
systemctl stop mariadb 2>/dev/null || true
apt -s remove mariadb-server mariadb-client
# 核对模拟输出并确认备份后，再执行下一行
apt remove mariadb-server mariadb-client
```

> 注意：不建议盲目卸载 `libmariadb3`，它可能被系统或其他软件依赖。Generic 二进制部署不要求卸载 `libmariadb3`。

---

## 5. 目录、用户与权限

Generic 二进制安装不会自动创建 `mysql` 用户，需要手动创建：

```bash
id mysql || sudo useradd -r -U -s /usr/sbin/nologin mysql
```

先用 `readlink -f /data/module/mysql` 确认入口指向 `/data/module/mysql-8.4.13.1-linux-glibc2.28-x86_64`，并用 `id mysql` 确认用户和组均已就绪。以下仅用于全新部署；已有数据库不要执行这段权限初始化。

先创建实例目录：

```bash
mkdir -p /data/module/mysql/{conf,data,binlog,relaylog,undo,tmp,logs,backup,run}
```

创建成功后再设置安装目录和实例目录权限：

```bash
chown -R root:root /data/module/mysql-8.4.13.1-linux-glibc2.28-x86_64
chown -h root:root /data/module/mysql
chown -R mysql:mysql /data/module/mysql/{data,binlog,relaylog,undo,tmp,logs,backup,run}
chmod 755 /data/module/mysql-8.4.13.1-linux-glibc2.28-x86_64
chmod 750 /data/module/mysql/{data,binlog,relaylog,undo,tmp,logs,backup,run}
```

`/data/module/mysql/run` 统一作为 MySQL socket 与 pid 目录，由部署步骤创建并授权给 `mysql` 用户。

确认权限：

```bash
ls -ld /data/module/mysql /data/module/mysql-8.4.13.1-linux-glibc2.28-x86_64
ls -ld /data/module/mysql/{conf,data,binlog,relaylog,undo,tmp,logs,backup,run}
```

---

## 6. MySQL 生产参数配置

### 6.1 写入 `/data/module/mysql/conf/my.cnf`

写入配置前先备份原文件；如果已存在 `my.cnf`，则生成一份带时间戳的备份：

```bash
[ -f /data/module/mysql/conf/my.cnf ] && cp /data/module/mysql/conf/my.cnf /data/module/mysql/conf/my.cnf.bak.$(date +%F-%H%M%S)
```

创建生产单体配置：

```bash
cat > /data/module/mysql/conf/my.cnf << 'EOF'
[client]
port = 13306
socket = /data/module/mysql/run/mysql.sock
default-character-set = utf8mb4

[mysql]
prompt = "\\u@\\h [\\d]> "
default-character-set = utf8mb4
show-warnings

[mysqld]
# basic
user = mysql
port = 13306
server_id = 1001
basedir = /data/module/mysql
datadir = /data/module/mysql/data
socket = /data/module/mysql/run/mysql.sock
pid-file = /data/module/mysql/run/mysqld.pid
tmpdir = /data/module/mysql/tmp

# network
bind-address = 0.0.0.0
mysqlx = 0
max_connections = 800
max_connect_errors = 100000
back_log = 1024
connect_timeout = 10
wait_timeout = 600
interactive_timeout = 600
net_read_timeout = 60
net_write_timeout = 60
max_allowed_packet = 64M

# charset and sql mode
character_set_server = utf8mb4
collation_server = utf8mb4_0900_ai_ci
init_connect = 'SET NAMES utf8mb4'
default_time_zone = '+08:00'
sql_mode = ONLY_FULL_GROUP_BY,STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_ENGINE_SUBSTITUTION

# table cache
open_files_limit = 65535
table_open_cache = 4000
table_definition_cache = 2000
table_open_cache_instances = 16

# memory
thread_cache_size = 128
tmp_table_size = 64M
max_heap_table_size = 64M
sort_buffer_size = 4M
join_buffer_size = 4M
read_buffer_size = 2M
read_rnd_buffer_size = 4M

# innodb core
innodb_buffer_pool_size = 6G
innodb_buffer_pool_instances = 6
innodb_data_file_path = ibdata1:1G:autoextend
innodb_undo_directory = /data/module/mysql/undo
innodb_file_per_table = 1
innodb_open_files = 4000
innodb_flush_method = O_DIRECT
innodb_flush_log_at_trx_commit = 1
innodb_doublewrite = 1
innodb_page_cleaners = 4
innodb_io_capacity = 1000
innodb_io_capacity_max = 4000
innodb_read_io_threads = 4
innodb_write_io_threads = 4
innodb_thread_concurrency = 0
innodb_lock_wait_timeout = 50
innodb_print_all_deadlocks = 1

# redo log
innodb_redo_log_capacity = 4G

# binlog
log_bin = /data/module/mysql/binlog/mysql-bin
binlog_format = ROW
binlog_row_image = FULL
binlog_expire_logs_seconds = 604800
sync_binlog = 1
max_binlog_size = 1G
log_bin_trust_function_creators = 0

# relay log reserved for future replication
relay_log = /data/module/mysql/relaylog/mysql-relay-bin
relay_log_recovery = 1

# logs
log_error = /data/module/mysql/logs/error.log
slow_query_log = 1
slow_query_log_file = /data/module/mysql/logs/slow.log
long_query_time = 1
log_queries_not_using_indexes = 0
log_slow_admin_statements = 1
log_slow_replica_statements = 1
general_log = 0
general_log_file = /data/module/mysql/logs/general.log

# performance schema
performance_schema = ON

# security
local_infile = 0
skip_name_resolve = 1
symbolic-links = 0
secure_file_priv = /data/module/mysql/tmp

# crash safe and compatibility
explicit_defaults_for_timestamp = 1
lower_case_table_names = 1

[mysqldump]
quick
single-transaction
max_allowed_packet = 64M

[myisamchk]
key_buffer_size = 64M
sort_buffer_size = 64M
read_buffer = 2M
write_buffer = 2M
EOF
```

设置配置文件权限：

```bash
chown root:root /data/module/mysql/conf/my.cnf
chmod 644 /data/module/mysql/conf/my.cnf
```

> 注意：`bind-address = 0.0.0.0` 表示监听本机所有 IPv4 地址，便于开发、运维工具和内网服务连接。该配置要求服务器外层已有防火墙、安全组、ACL、VPN、堡垒机或统一网络边界保护，禁止将 MySQL 端口直接暴露到公网。`port = 13306` 为本文示例端口，生产环境不得使用 MySQL 默认端口 `3306`。

### 6.2 端口规划要求

MySQL 生产实例禁止使用默认端口 `3306`。端口规划必须遵循《服务器端口统一规划规范.md》，MySQL 统一使用 `13300 ~ 13399` 端口段，单体标准端口为 `13306`。实际部署时应由团队在资产台账自行分配，确保端口不冲突、可审计、可回溯。

单体实例固定使用 `13306`；同一主机部署多实例时，从 `13306` 起在 `13300 ~ 13399` 范围顺序分配并登记到 CMDB。

端口变更时，必须同步修改以下位置：

- `/data/module/mysql/conf/my.cnf` 中 `[client]` 和 `[mysqld]` 的 `port`；
- 启动、验证和巡检命令中的端口检查；
- 外层防火墙、安全组、负载均衡或堡垒机访问策略；
- CMDB、资产台账、监控系统和应用连接串。

### 6.4 按服务器内存调整示例


| 物理内存   | `innodb_buffer_pool_size` | `innodb_buffer_pool_instances` | `max_connections` |
| ------ | ------------------------- | ------------------------------ | ----------------- |
| 8 GB   | 4G                        | 4                              | 300               |
| 16 GB  | 10G                       | 8                              | 800               |
| 32 GB  | 20G                       | 8                              | 1000              |
| 64 GB  | 40G                       | 8                              | 1500              |
| 128 GB | 80G                       | 8                              | 2000              |


写好 `my.cnf` 后，按运行库的使用方式任选一组命令。使用系统库（含方式 A）时执行：

```bash
sudo -u mysql /data/module/mysql/bin/mysqld --defaults-file=/data/module/mysql/conf/my.cnf --validate-config
echo $?
```

服务端使用隔离库时执行：

```bash
MYSQL_COMPAT_LIBS=/data/module/mysql-compat/lib/x86_64-linux-gnu:/data/module/mysql-compat/usr/lib/x86_64-linux-gnu
sudo -u mysql env LD_LIBRARY_PATH="$MYSQL_COMPAT_LIBS" /data/module/mysql/bin/mysqld --defaults-file=/data/module/mysql/conf/my.cnf --validate-config
echo $?
```

`echo $?` 应输出 `0`。如有配置错误或缺库报错，修正并重新校验后再初始化。

---

## 7. 初始化数据库

### 7.1 初始化前确认

初始化会创建系统库。必须确认数据目录为空。

> 注意：`lower_case_table_names = 1` 必须在初始化数据目录前确定。初始化完成后不要直接修改该参数，避免 MySQL 数据字典和表名大小写规则不一致。

```bash
ls -la /data/module/mysql/data
ls -la /data/module/mysql/undo
```

如果目录已有内容，不要直接删除，先确认是否是历史实例。

### 7.2 执行初始化

确认第 6 节校验通过后，按运行库的使用方式任选一条初始化命令，生成临时 root 密码。使用系统库（含方式 A）时执行：

```bash
sudo /data/module/mysql/bin/mysqld --defaults-file=/data/module/mysql/conf/my.cnf --initialize --user=mysql
```

服务端使用隔离库时执行下列命令。若已换终端，先重新执行第 6 节的 `MYSQL_COMPAT_LIBS` 赋值。

```bash
sudo env LD_LIBRARY_PATH="$MYSQL_COMPAT_LIBS" /data/module/mysql/bin/mysqld --defaults-file=/data/module/mysql/conf/my.cnf --initialize --user=mysql
```

查看临时密码：

```bash
grep 'temporary password' /data/module/mysql/logs/error.log
```

仅测试环境可用下列命令替代上面的安全初始化。服务端使用隔离库时，沿用上一条带兼容库的命令，将 `--initialize` 换成 `--initialize-insecure`。

```bash
mysqld --defaults-file=/data/module/mysql/conf/my.cnf --initialize-insecure --user=mysql
```

---

## 8. systemd 服务配置

Generic 二进制安装不会自带 systemd 服务文件，需要手动创建。

```bash
sudo vim /etc/systemd/system/mysqld.service
```

写入以下配置。若服务文件已存在，先备份并核对原配置。

```ini
[Unit]
Description=MySQL Server 8.4
Documentation=https://dev.mysql.com/doc/refman/8.4/en/
After=network.target syslog.target

[Service]
User=mysql
Group=mysql
Type=notify
ExecStart=/data/module/mysql/bin/mysqld --defaults-file=/data/module/mysql/conf/my.cnf
LimitNOFILE=65535
LimitNPROC=65535
PrivateTmp=false
Restart=on-failure
RestartSec=5s
TimeoutStartSec=600
TimeoutStopSec=600

[Install]
WantedBy=multi-user.target
```

服务端使用第 4.5.1 节的隔离库时，在同一个文件的 `[Service]` 下补一行：

```ini
Environment="LD_LIBRARY_PATH=/data/module/mysql-compat/lib/x86_64-linux-gnu:/data/module/mysql-compat/usr/lib/x86_64-linux-gnu"
```

保存后重新加载并确认服务文件：

```bash
sudo systemctl daemon-reload
```

```bash
systemctl cat mysqld
systemctl show mysqld -p FragmentPath -p DropInPaths -p Environment -p EnvironmentFiles -p UnsetEnvironment
```

`FragmentPath` 应指向 `/etc/systemd/system/mysqld.service`。服务端使用隔离库时，确认 `Environment` 中的 `LD_LIBRARY_PATH` 与上面一致，且未被 `EnvironmentFiles` 列出的文件覆盖或被 `UnsetEnvironment` 清除。服务端改用系统库时，只清理本实例旧配置中指向 `mysql-compat` 的设置，包括相关 drop-in 或环境文件，再重新加载并复查。确认后继续第 9 节。

> 注意：`ExecStart` 使用 `/data/module/mysql/bin/mysqld` 软链接路径。升级时只切换 `/data/module/mysql` 软链接，服务文件通常不需要修改。

---

## 9. 启动与安全加固

### 9.1 启动 MySQL

```bash
systemctl enable mysqld
systemctl start mysqld
systemctl status mysqld --no-pager
```

查看日志：

```bash
tail -100 /data/module/mysql/logs/error.log
ss -lntp | grep ':13306'
```

### 9.2 生成生产环境强密码

生产密码必须随机生成，不要使用人工编造的 `Mysql@123`、`P@ssw0rd`、`Admin@123456`、姓名、项目名、公司名、手机号、生日、常见单词等可猜测内容。

如果企业密码规范要求必须包含大小写字母、数字和特殊字符，推荐使用以下方式生成：

```bash
LC_ALL=C tr -dc 'A-Za-z0-9_@%+=:,.~!#$^*-' < /dev/urandom | head -c 48; echo
```

该命令会生成类似 `P@ssw0rd` 风格但真正随机的复杂密码。字符集刻意避开了空格、单引号、双引号、反斜杠、反引号、分号、管道符等容易影响 SQL、Shell 或配置文件解析的字符。

如果现场更重视命令行和配置文件转义安全，且企业密码策略不强制要求特殊字符，也可使用十六进制随机密码：

```bash
openssl rand -hex 32
```

真实密码不要写入文档、提交到 Git 仓库或发送到群聊，应保存到企业密码管理系统或受控密钥管理平台。

### 9.3 修改 root 密码

使用初始化生成的临时密码登录：

```bash
mysql -uroot -p -S /data/module/mysql/run/mysql.sock
```

将前一步生成的随机密码保存到密码管理系统，并替换下方占位符：

```sql
ALTER USER 'root'@'localhost' IDENTIFIED BY '<ROOT_STRONG_PASSWORD>';
FLUSH PRIVILEGES;
```

> 注意：不要在文档、脚本、工单中保留真实生产密码。上面的密码只是示例，生产必须使用密码管理系统生成并托管。

### 9.4 删除匿名用户和无用账号

```sql
SELECT user, host, account_locked, plugin FROM mysql.user ORDER BY user, host;
DROP USER IF EXISTS ''@'localhost';
DROP USER IF EXISTS ''@'%';
FLUSH PRIVILEGES;
```

### 9.5 创建远程运维账号

root 仅允许本机登录。远程运维统一使用独立账号，并限制为堡垒机或运维网段：

```sql
DROP USER IF EXISTS 'root'@'%';
CREATE USER 'dbadmin'@'10.10.30.%' IDENTIFIED BY '<DBADMIN_STRONG_PASSWORD>';
GRANT ALL PRIVILEGES ON *.* TO 'dbadmin'@'10.10.30.%' WITH GRANT OPTION;
FLUSH PRIVILEGES;
```

将 `10.10.30.%` 替换为实际堡垒机或运维网段，禁止使用 `%` 放开所有来源。

### 9.6 创建业务账号

示例：业务库名为 `appdb`，业务服务器网段为 `10.10.20.%`。

```sql
CREATE DATABASE IF NOT EXISTS appdb DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
CREATE USER 'app_user'@'10.10.20.%' IDENTIFIED BY 'ChangeMe_App_Strong_Password_2026!';
GRANT SELECT, INSERT, UPDATE, DELETE, EXECUTE ON appdb.* TO 'app_user'@'10.10.20.%';
FLUSH PRIVILEGES;
```

如业务需要 DDL 权限，建议拆分迁移账号：

```sql
CREATE USER 'app_ddl'@'10.10.20.%' IDENTIFIED BY 'ChangeMe_DDL_Strong_Password_2026!';
GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, ALTER, INDEX, DROP, REFERENCES, EXECUTE ON appdb.* TO 'app_ddl'@'10.10.20.%';
FLUSH PRIVILEGES;
```

**推荐：** 应用运行账号不授予 `CREATE`、`ALTER`、`DROP` 权限；数据库变更通过迁移账号和变更流程执行。

### 9.7 可选：启用密码校验组件

MySQL 8.4 可使用 `validate_password` 组件增强密码策略。

```sql
INSTALL COMPONENT 'file://component_validate_password';
SHOW VARIABLES LIKE 'validate_password%';
SET PERSIST validate_password.policy = 'STRONG';
SET PERSIST validate_password.length = 14;
SET PERSIST validate_password.mixed_case_count = 1;
SET PERSIST validate_password.number_count = 1;
SET PERSIST validate_password.special_char_count = 1;
```

---

## 10. 网络边界与访问控制

### 10.1 确认外层网络边界

本文默认 MySQL 监听所有本机 IPv4 地址：

```ini
bind-address = 0.0.0.0
```

该配置用于满足开发、运维工具、监控和内网服务的远程连接需求。部署前必须确认服务器外层已有防火墙、安全组、VPN、堡垒机或其他网络边界保护，MySQL 端口不得直接暴露到公网。

确认监听状态：

```bash
ss -lntp | grep ':13306'
```

### 10.2 访问来源控制

本文不重复维护本机 UFW 规则，主机防火墙基线由《Ubuntu24.04生产环境初始化手册.md》统一规定。部署前需要确认以下事项：

- TCP `13306` 仅对可信内网、办公网、VPN、堡垒机或应用服务器开放；
- 禁止从公网直接访问 TCP `13306`；
- 管理入口与数据库入口应分离授权；
- 访问来源调整应同步记录到资产台账、CMDB 或网络策略记录中。

### 10.3 MySQL 账号来源限制

网络边界之外，MySQL 账号仍应限制来源和权限。开发、运维和业务账号应分别创建，避免共用高权限账号；除非来源网络已被统一收敛，否则不建议给高权限账号配置 `%` 来源。

---

## 11. 变更与回滚建议

服务端使用隔离库时，本章手动执行 `mysqld` 参照第 6 节带上兼容库路径。升级或回滚前，按第 4.5 节重新检查目标版本的运行库。

### 11.1 配置变更流程

1. 记录变更目的、影响范围和回滚方案；
2. 备份 `/data/module/mysql/conf/my.cnf`；
3. 在测试环境验证参数；
4. 使用 `mysqld --validate-config` 检查配置；
5. 选择低峰窗口执行；
6. 重启前确认业务连接池重连能力；
7. 重启后验证服务、日志、参数和业务读写。

示例：

```bash
cp /data/module/mysql/conf/my.cnf /data/module/mysql/conf/my.cnf.bak.$(date +%F-%H%M%S)
mysqld --defaults-file=/data/module/mysql/conf/my.cnf --validate-config
systemctl restart mysqld
systemctl status mysqld --no-pager
```

### 11.2 回滚配置

```bash
cp /data/module/mysql/conf/my.cnf.bak.<时间戳> /data/module/mysql/conf/my.cnf
mysqld --defaults-file=/data/module/mysql/conf/my.cnf --validate-config
systemctl restart mysqld
```

### 11.3 Generic 二进制版本升级流程

Generic 二进制部署的升级原则是：**新版本解压到新目录，验证通过后切换软链接，不覆盖旧版本目录**。

升级前准备：

```bash
mysql --version
mysqld --version
readlink -f /data/module/mysql
cp /data/module/mysql/conf/my.cnf /data/module/mysql/conf/my.cnf.bak.$(date +%F-%H%M%S)
```

上传并校验新版本安装包：

```bash
cd /opt/software/mysql
sha256sum -c mysql-8.4.y-linux-glibc2.28-x86_64.tar.xz.sha256
```

解压新版本：

```bash
tar -xJf mysql-8.4.y-linux-glibc2.28-x86_64.tar.xz -C /data/module/
chown -R root:root /data/module/mysql-8.4.y-linux-glibc2.28-x86_64
chmod 755 /data/module/mysql-8.4.y-linux-glibc2.28-x86_64
```

停机窗口内切换：

```bash
systemctl stop mysqld
# 确认 /data/module/mysql 是软链接后再切换
ln -sfnT mysql-8.4.y-linux-glibc2.28-x86_64 /data/module/mysql
mysqld --defaults-file=/data/module/mysql/conf/my.cnf --validate-config
systemctl start mysqld
systemctl status mysqld --no-pager
mysql --version
mysqladmin -uroot -p -S /data/module/mysql/run/mysql.sock ping
```

升级后验证：

```sql
SELECT VERSION();
SHOW VARIABLES LIKE 'basedir';
SHOW VARIABLES LIKE 'datadir';
SHOW BINARY LOGS;
```

> 注意：跨大版本升级不能只切换二进制目录，必须按官方升级路径执行兼容性检查、备份和升级验证。MySQL 8.4 LTS 补丁版本内升级也应先在测试环境验证。

### 11.4 Generic 二进制版本回滚流程

回滚前必须确认数据文件没有发生不可逆升级。补丁版本回滚也需要谨慎评估，尤其是已经启动过新版本并执行过写入的场景。

查看当前版本与旧版本目录：

```bash
readlink -f /data/module/mysql
ls -ld /data/module/mysql-8.4.*
```

停机并切回旧版本：

```bash
systemctl stop mysqld
# 确认 /data/module/mysql 是软链接后再切换
ln -sfnT mysql-8.4.13.1-linux-glibc2.28-x86_64 /data/module/mysql
cp /data/module/mysql/conf/my.cnf.bak.<时间戳> /data/module/mysql/conf/my.cnf
mysqld --defaults-file=/data/module/mysql/conf/my.cnf --validate-config
systemctl start mysqld
systemctl status mysqld --no-pager
mysql --version
```

回滚后验证：

```bash
mysqladmin -uroot -p -S /data/module/mysql/run/mysql.sock ping
tail -100 /data/module/mysql/logs/error.log
```

```sql
SELECT VERSION();
SHOW VARIABLES LIKE 'basedir';
SHOW VARIABLES LIKE 'datadir';
```

### 11.5 版本资产登记建议

Generic 二进制安装不进入 dpkg 数据库，因此团队必须维护资产记录。建议至少登记：


| 字段       | 示例                                                                      |
| -------- | ----------------------------------------------------------------------- |
| 主机名      | `mysql-prod-01`                                                         |
| 内网 IP    | `10.10.10.15`                                                           |
| MySQL 版本 | `8.4.13.1`                                                                 |
| 安装包名称    | `mysql-8.4.13.1-linux-glibc2.28-x86_64.tar.xz`                             |
| SHA256   | `<实际校验值>`                                                               |
| 当前软链接    | `/data/module/mysql -> /data/module/mysql-8.4.13.1-linux-glibc2.28-x86_64` |
| 配置文件     | `/data/module/mysql/conf/my.cnf`                                        |
| 数据目录     | `/data/module/mysql/data`                                               |
| 端口       | `13306`                                                                 |
| 部署人      | `<姓名>`                                                                  |
| 部署时间     | `<YYYY-MM-DD HH:MM>`                                                    |
| 回滚版本     | `mysql-8.4.w-linux-glibc2.28-x86_64`                                    |


### 11.6 备份建议

单体生产库至少应具备以下备份能力：


| 类型        | 建议      | 说明                                                         |
| --------- | ------- | ---------------------------------------------------------- |
| 全量备份      | 每日一次    | 可使用 MySQL Enterprise Backup、Percona XtraBackup 或 mysqldump |
| binlog 备份 | 实时或定时同步 | 支持时间点恢复                                                    |
| 备份保留      | 7~30 天  | 结合容量和合规要求                                                  |
| 恢复演练      | 每月至少一次  | 只备份不演练等于没有备份                                               |


`mysqldump` 小库备份示例：

```bash
mkdir -p /data/module/mysql/backup/$(date +%F)
mysqldump -uroot -p \
  --single-transaction \
  --routines \
  --triggers \
  --events \
  --set-gtid-purged=OFF \
  --all-databases \
  | gzip > /data/module/mysql/backup/$(date +%F)/all-databases.sql.gz
```

> 注意：大库不建议依赖 `mysqldump` 作为唯一备份方式，应使用物理热备工具并定期做恢复演练。

---

## 参考链接

- MySQL 8.4 Reference Manual: [https://dev.mysql.com/doc/refman/8.4/en/](https://dev.mysql.com/doc/refman/8.4/en/)
- MySQL 8.4 Release Notes: [https://dev.mysql.com/doc/relnotes/mysql/8.4/en/](https://dev.mysql.com/doc/relnotes/mysql/8.4/en/)
- [MySQL APT 仓库](https://dev.mysql.com/downloads/repo/apt/)
- [MySQL APT 安装指南](https://dev.mysql.com/doc/refman/8.4/en/linux-installation-apt-repo.html)
- Installing MySQL on Unix/Linux Using Generic Binaries: [https://dev.mysql.com/doc/refman/8.4/en/binary-installation.html](https://dev.mysql.com/doc/refman/8.4/en/binary-installation.html)
