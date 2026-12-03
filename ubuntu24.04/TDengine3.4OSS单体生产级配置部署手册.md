# Ubuntu 24.04 TDengine TSDB-OSS 3.4 单体生产级配置部署手册

以仓库既有 `3.4.1.13` 为对照版本。只在厂商明确支持 Ubuntu 24.04、对应架构且通过安全审批时部署。本文使用厂商完整服务端 DEB；如果发布渠道不提供该组合的 DEB，停止并确认获批的 Noble 安装制品，不用 RPM、`alien` 或任意版本代替。以下为新实例；改老实例 FQDN 或端口前必须单独评估节点元数据与迁移。

## 1. 安装前检查与安装

```bash
cat /etc/os-release
dpkg --print-architecture
hostname -f
sudo ss -lntp
findmnt --mountpoint /data
```

先保证服务端及客户端都能解析拟用的 FQDN，留出以下端口并按[端口规范](服务器端口统一规划规范.md)限制来源。先隔离业务网，避免安装程序自动启动默认配置后暴露服务。

从厂商渠道下载匹配的 DEB，在独立空目录保存，用发布方可信摘要核对 `sha256sum`；用 `dpkg-deb -f /实际路径/服务端.deb Package Version Architecture` 确认包与版本，再执行：

```bash
sudo apt install /实际路径/服务端.deb
systemctl list-unit-files 'taos*'
sudo systemctl cat taosd.service
```

确认实际服务、配置路径及运行身份；只有确需 REST 时启用 `taosadapter`。不启用没有业务用途的可选组件。若安装过程已用默认身份初始化了节点，先核对 `SHOW DNODES`；不要试图强改已经初始化节点的 FQDN 与端口，按站点迁移流程重新初始化干净环境。

## 2. 规划并配置单节点

对于未初始化的实例，在首次运行前设置 `/etc/taos/taos.cfg`（以 `systemctl cat` 查到的位置为准），替换为实际可解析域名；避免保留重复键。

```conf
fqdn td01.example.com
firstEp td01.example.com:16030
serverPort 16030
```

先保留包默认数据和日志目录，验证它们所在的卷容量。若明确使用 `/data`，先停止涉及的服务，核对 `User` 与权限，建专用目录，并用 `dataDir`、`logDir` 指向它；对 `taosd` 加 `RequiresMountsFor=/data`。有旧数据时先做完整迁移和回退计划，不把旧目录和空目录混用。

如使用 REST，按实际版本的 `taosadapter.toml` 设置 HTTP 监听端口 `16041`；如启用其他组件，分别依据该版本的配置将端口与依赖对齐，不默认开放 `16043`、`16060`。不把客户端发现的原生端点留在旧默认端口。通过 drop-in 改动单元后先运行 `sudo systemctl daemon-reload`。

```bash
sudo systemctl enable --now taosd.service
sudo systemctl status taosd.service --no-pager
sudo ss -lntp
```

确认原生端口后进入 `taos -h td01.example.com -P 16030` 管理会话；用安全方式认证，并在开放业务流量前轮换默认管理员凭据、创建最小权限业务账户。检查 `SHOW DNODES;` 端点和在线状态，执行隔离业务库的建表、写入、查询测试；REST 还需用经认证的客户端单独测试。

## 3. 验收、备份和恢复

用 `journalctl -b -u taosd --no-pager`、监听列表、连接探针和磁盘容量告警验收。用匹配版本的 `taosdump --help` 核对导入导出参数，使用批准的认证方式备份；例如以相同账户参数运行 `taosdump -h td01.example.com -P 16030 -D 业务库 -o 备份目录`，再在隔离实例使用 `taosdump -i 备份目录` 恢复。核对表、时间范围和行数，保护备份中的数据及凭据。升级前保存配置、安装包和可恢复备份；格式不兼容时恢复备份而非让旧进程直接打开新数据目录。
