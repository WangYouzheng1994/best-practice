# Ubuntu 24.04 MySQL 8.4 LTS 单体生产级配置部署手册

Ubuntu 自带 `mysql-server` 不等于 Oracle MySQL 8.4。此处采用 Oracle 签名 APT 源；先确认 Ubuntu 24.04 和架构受支持。仅适用全新部署；有 MySQL/MariaDB 数据时不要混装，单独做迁移。

## 1. 选择并安装 8.4 LTS

从 [MySQL APT 仓库](https://dev.mysql.com/downloads/repo/apt/) 获取当前配置 DEB，经批准和校验后放到独立下载目录。以下用实际绝对路径替换示例。安装交互界面选 `mysql-8.4-lts`，刷新索引后必须先确认候选版本再装服务端。

```bash
sudo apt install /实际下载目录/mysql-apt-config_实际版本_all.deb
sudo apt update
apt-cache policy mysql-community-server mysql-server
sudo apt install mysql-community-server
systemctl status mysql --no-pager
sudo mysql -p -e 'SELECT VERSION();'
```

初始化时设置符合要求的本机 root 密码并存入密钥库，不保存到命令行参数。服务名称、包及版本以现场输出为准。若镜像采用 socket 认证，使用 `sudo mysql` 登录而非强行修改 root 认证插件。

## 2. 配置监听、账号和存储

确认 `/etc/mysql/my.cnf` 的 include 顺序及有效配置。新建本地配置片段（典型为 `/etc/mysql/mysql.conf.d/90-site.cnf`），先保留本地监听；业务远程接入时替换为业务网 IP，同时核对 MySQL X Plugin 的监听（不需要时关闭）。

```ini
[mysqld]
port=13306
bind-address=127.0.0.1
mysqlx=OFF
```

```bash
sudo -u mysql mysqld --validate-config
sudo systemctl restart mysql
sudo ss -lntp
mysql --protocol=TCP -h 127.0.0.1 -P 13306 -u root -p -e 'SELECT VERSION();'
```

若 root 只使用 socket，改用已授权的 TCP 账号验证。不要禁用 AppArmor；默认数据目录 `/var/lib/mysql`，须确保其所在卷容量足够。若用专用盘，可在首次安装前规划专用挂载，或停库备份后迁移，并验证目录权限、AppArmor 规则和 `RequiresMountsFor=`。不能只改 `datadir` 就切换。

在本机管理会话创建业务账户（示例为单一应用 IP；替换密码与 IP，证书应受客户端信任）：

```sql
CREATE DATABASE appdb CHARACTER SET utf8mb4;
CREATE USER 'app'@'192.0.2.20' IDENTIFIED BY '替换为密钥库生成的密码' REQUIRE SSL;
GRANT SELECT, INSERT, UPDATE, DELETE ON appdb.* TO 'app'@'192.0.2.20';
```

按[端口规范](服务器端口统一规划规范.md)只放行相应源；从应用端用校验证书身份的连接（如 `--ssl-mode=VERIFY_IDENTITY` 加信任 CA）验收。迁移 DDL 用独立账号。不要开放远程 root。

## 3. 备份恢复与回滚

对 InnoDB 业务库用 `mysqldump --single-transaction --set-gtid-purged=OFF --routines --events --triggers -u root -p appdb` 导出到仅备份账号可读的独立存储；备份时禁止并发 DDL。另行备份账号授权、配置和按恢复目标保留 binlog。用 `mysql -u root -p appdb < 备份.sql` 在隔离同版本实例恢复并验证；不要将其直接导入在线库。监控连接数、慢查询、磁盘和备份时效。配置失败恢复配置文件；版本升级回退使用已验证的备份或旧实例，不降级打开已升级的数据目录。
