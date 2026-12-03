# Ubuntu 24.04 Docker 生产级安装配置运维手册

## 1. 安装前检查

```bash
. /etc/os-release; printf '%s %s
' "$ID" "$VERSION_CODENAME"
dpkg --print-architecture
findmnt --mountpoint /data
dpkg -l docker.io docker-ce containerd containerd.io podman-docker
```

确认 `ubuntu noble`、数据盘和既有运行时。下文是全新主机安装，已有 Docker、Kubernetes 或 containerd 时先迁移和备份，不直接卸包。使用 Docker 官方 Noble 仓库中在支持范围内且通过测试的版本，不抄 CentOS 的旧 RPM 版本。

## 2. 安装 Docker Engine 和 Compose v2

```bash
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
printf 'Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: noble
Components: stable
Architectures: %s
Signed-By: /etc/apt/keyrings/docker.asc
' "$(dpkg --print-architecture)" | sudo tee /etc/apt/sources.list.d/docker.sources
sudo apt update
apt-cache policy docker-ce docker-ce-cli containerd.io docker-compose-plugin
```

以上安装前置工具、获取官方签名密钥、写入仅使用该密钥的 DEB 源并查看候选版本。核对签名来源和版本后再安装；严格变更控制时用 `软件包=完整版本` 并记录依赖版本。

```bash
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo docker version
sudo docker compose version
```

安装可能启动服务。`docker` 组等同于广泛的主机管理权限，默认由授权管理员用 `sudo` 管理，不给业务账号加入该组。

## 3. 日志、数据目录和网络

在全新安装上备份已有 `/etc/docker/daemon.json`（若存在），用 `sudoedit` 合并以下字段，不要覆盖其他配置。为了不把旧数据迁移误当成改一个配置，本例保留发行版默认存储位置；使用 `/data` 时，另行规划 Docker 与 containerd 的存储、停机同步和 systemd 挂载依赖。

```json
{
  "log-driver": "local",
  "log-opts": { "max-size": "20m", "max-file": "5" }
}
```

```bash
sudo dockerd --validate --config-file=/etc/docker/daemon.json
sudo systemctl enable docker.service
sudo systemctl restart docker.service
sudo docker info
```

校验配置、启用开机启动、在维护窗口重启并查看引擎信息。日志默认值只影响随后创建的容器。发布端口先限定绑定地址；不能只依赖 UFW。不要开放未认证 Docker API，不配置不明镜像加速站。私有仓库 CA 经审批放到 `/etc/docker/certs.d/仓库地址[:端口]/ca.crt`，不要以关闭 TLS 校验代替。

## 4. 验收和回退

用批准的镜像摘要测试 `sudo docker run --rm 镜像@sha256:摘要`，用 `sudo docker compose config -q` 验证应用配置。确认内外访问边界、日志轮转、卷备份和重启恢复。变更失败用 `sudo journalctl -u docker -b --no-pager -n 80` 排查，恢复先前配置再校验、重启；镜像降级必须确认卷数据格式兼容。
