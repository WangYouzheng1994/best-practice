# Ubuntu 24.04 Redis 7.2 单体生产级配置部署手册

Redis 7.2 为兼容现有业务的版本线；生产须选择经审批、仍满足安全维护要求的补丁版本，并审查许可证。不要假定 Noble APT 自带 7.2，也不要在已有 Redis 服务上直接覆盖。此处使用已验签或核对可信摘要的上游源码（含 TLS 构建）。

## 1. 安装与目录

```bash
sudo apt update
sudo apt install build-essential pkg-config libssl-dev tcl openssl
findmnt --mountpoint /data
sudo ss -lntp
```

依次安装编译依赖、确认数据盘 UUID 和监听。由普通账号把已验证的源码解压到独立空目录，再进入该源码目录构建（不是在生产服务目录编译）。

```bash
make BUILD_TLS=yes
make test
src/redis-server --version
sudo install -d -o root -g root -m 0755 /opt/redis-7.2/bin
sudo install -m 0755 src/redis-server src/redis-cli src/redis-check-aof src/redis-check-rdb /opt/redis-7.2/bin/
```

测试失败不要安装。记录准确补丁版本和摘要。确认没有同名服务，并创建专用系统账号（已存在时核对用途后跳过）：

```bash
sudo useradd --system --user-group --no-create-home --shell /usr/sbin/nologin redis72
sudo install -d -o root -g redis72 -m 0750 /etc/redis72
sudo install -d -o redis72 -g redis72 -m 0750 /data/redis/16379
openssl rand -hex 32
```

最后一条仅在安全终端生成随机密码，存入密钥库。创建 `/etc/redis72/redis.conf`，属主 `root:redis72`、权限 `0640`，替换密码占位符；只有经授权的服务能读配置。

```conf
bind 127.0.0.1
protected-mode yes
port 16379
daemonize no
logfile ""
dir /data/redis/16379
appendonly yes
appendfsync everysec
maxmemory 1gb
maxmemory-policy noeviction
requirepass 替换为生成的随机密码
```

`1gb` 是示例，按节点容量留足 fork、缓冲和系统开销。`everysec` 不能保证零丢失。远程访问仅在批准的私有可信网络或加密链路上接入；Redis 密码并不加密流量。应用支持 ACL 时为应用设独立用户、键与命令权限，不共享管理员密码。

## 2. 注册 systemd 并验证

写入 `/etc/systemd/system/redis72.service`：

```ini
[Unit]
AssertPathIsMountPoint=/data
Description=Redis 7.2
After=network-online.target
Wants=network-online.target
RequiresMountsFor=/data/redis/16379

[Service]
Type=simple
User=redis72
Group=redis72
ExecStart=/opt/redis-7.2/bin/redis-server /etc/redis72/redis.conf
Restart=on-failure
LimitNOFILE=65536
NoNewPrivileges=yes

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemd-analyze verify /etc/systemd/system/redis72.service
sudo systemctl daemon-reload
sudo systemctl enable --now redis72.service
/opt/redis-7.2/bin/redis-cli -p 16379 --askpass PING
```

依次验证单元、加载配置、启动并启用开机启动、等待 `PONG`。真实应用接入前验证监听、认证和拒绝越权操作。失败时看 `sudo journalctl -u redis72 -b`。

## 3. 备份与恢复

用授权客户端运行 `BGSAVE` 并检查 `INFO persistence` 中 `rdb_last_bgsave_status:ok` 和时间，再复制生成的 `dump.rdb` 到独立存储。要保留 AOF 时用停写停服务后的完整数据目录备份，含 AOF 目录和清单，不能只复制一个片段。用隔离同版本实例恢复并验证。仅用 RDB 恢复时先以 `appendonly no` 启动干净恢复实例，核验数据后再按流程启用 AOF；不要让旧 AOF 覆盖 RDB。升级失败恢复旧程序、配置和兼容的数据备份，不强行降级复用新格式。
