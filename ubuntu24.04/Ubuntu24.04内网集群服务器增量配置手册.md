# Ubuntu 24.04 内网集群服务器增量配置手册

先逐台完成[生产初始化](Ubuntu24.04生产环境初始化手册.md)。新节点先不接入负载均衡，不承载写入。记录角色、故障域、固定地址、服务端口、证书、备份位置和回滚负责人。

## 1. 命名、DNS 和网络

核对 `hostnamectl`、`ip -br addr`、`ip route`、`resolvectl status`，从应用、运维以及同集群节点分别执行 `getent ahosts 节点域名`、`ip route get 节点IP`。管理网、业务网和复制网分别规划，不用 `/etc/hosts` 隐藏 DNS 故障。按[端口规范](服务器端口统一规划规范.md)设置双向依赖；只开放需要的源网段。

## 2. 时间、APT 和内部 CA

```bash
sudo apt install chrony
sudoedit /etc/chrony/chrony.conf
sudo systemctl restart chrony
chronyc sources -v
chronyc tracking
```

编辑时检查 `/etc/chrony/sources.d/` 和 DHCP 下发源，按策略配置 `server 实际NTP域名 iburst`，移除不批准的源；检查同步源和偏差，不并行运行其他校时守护进程。APT 使用批准签名的 Noble 仓库，逐节点记录 `apt-cache policy` 和 `dpkg-query -W`，先在金丝雀验证。确认指纹后将批准的 PEM 根证书以独立 `.crt` 文件装入 `/usr/local/share/ca-certificates/`，运行 `sudo update-ca-certificates`，用实际 HTTPS 服务验证。不关闭 TLS 校验；回退时只移除本次新增 CA 再更新证书库。

## 3. 一致性与接入

检查 `sudo -l`、`sudo sshd -t`、`sudo ufw status verbose`、`sudo aa-status`、`findmnt --mountpoint /data`；设置各服务账户、数据权限和挂载依赖。配置管理只覆盖明确拥有的文件，先比较差异，再单节点应用；不把生产密钥写到 Git。使用集中的日志、指标和备份平台，确认日志带主机标识、隔离失败的节点可告警、备份能异机恢复。

## 4. 验收、切换和回退

从真实调用网段验证服务端口与认证，从非授权网段验证拒绝。核对健康检查、故障域分布、容量与复制状态后逐步加权接入。每次只变更一个可安全退出的故障域；保留仲裁和最小副本数。失败后摘除新节点、停止写入、恢复配置并检查复制；已经接收写入的节点先判断数据一致性，不能盲目回到旧副本。
