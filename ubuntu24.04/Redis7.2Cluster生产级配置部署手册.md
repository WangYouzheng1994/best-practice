# Ubuntu 24.04 Redis 7.2 Cluster 生产级配置部署手册

本例初始 3 主 3 从，每节点一实例，把对应主从分布到不同故障域。客户端必须支持 Redis Cluster 重定向并能访问全部节点的业务地址；不是用一个普通 TCP 负载均衡地址代替。Redis Cluster 为异步复制，不能承诺零丢失。

## 1. 部署六个节点

先按[单体手册](Redis7.2单体生产级配置部署手册.md)安装和注册服务。只使用空实例，均使用 `16379`，每节点配置 `bind 127.0.0.1 本节点私网IP`，并使用经批准的统一初始认证密钥。私网隔离之外应先完成 TLS 设计。放行应用到 `16379`，集群成员间双向 `16379`、`36379`；应用不得访问 Bus。每节点追加以下配置（将示例 IP 替换为各自地址）：

```conf
cluster-enabled yes
cluster-config-file nodes.conf
cluster-node-timeout 15000
cluster-announce-ip 192.0.2.11
cluster-announce-port 16379
cluster-port 36379
cluster-announce-bus-port 36379
masterauth 替换为与节点requirepass匹配的密码
```

`nodes.conf` 由 Redis 在数据目录内维护，不手工复制到其他节点。用 `sudo systemctl restart redis72` 启用配置，逐台检查日志、监听及节点间可达性。

## 2. 创建与验收

从受信的管理节点执行一次；将所有示例 IP 换成真实地址。输入密码后检查工具给出的主从分配，确认跨故障域再接受。

```bash
/opt/redis-7.2/bin/redis-cli --askpass --cluster create   192.0.2.11:16379 192.0.2.12:16379 192.0.2.13:16379   192.0.2.14:16379 192.0.2.15:16379 192.0.2.16:16379 --cluster-replicas 1
/opt/redis-7.2/bin/redis-cli --askpass --cluster check 192.0.2.11:16379
/opt/redis-7.2/bin/redis-cli --askpass -h 192.0.2.11 -p 16379 CLUSTER INFO
```

验收 `cluster_state:ok`、16384 槽就绪、没有遗漏槽，节点和副本分布正确。业务客户端实测 `MOVED` 重定向、带 TTL 写入和读回；批量多键命令注意同槽约束。若分配错误，在开业务前调整副本关系，不能对有数据集群盲目重新 `--cluster create`。

## 3. 运维、备份和回退

记录节点 ID、槽位和主从关系。计划变更先确认每主有健康副本，一次只变更一个节点并复验。新增主节点不会自动得到槽位，另行审批并演练 reshard。备份需覆盖所有主分片与对应拓扑、配置和认证材料；有跨分片一致性要求先停业务写入并协调快照。用隔离集群按分片恢复、验证槽位和抽样数据；不要用单个节点的 RDB 代表全集群。
