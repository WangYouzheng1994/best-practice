# Ubuntu 24.04 Docker 生产级安装配置运维手册

## 目录

1. [安装前检查](#1-安装前检查)
2. [安装 Docker](#2-安装-docker-engine-和-compose-v2)
3. [配置内核参数](#3-配置内核参数)
4. [配置 daemon.json](#4-配置-daemonjson)
5. [启动 Docker](#5-启动-docker)
6. [配置私有仓库证书](#6-配置私有仓库证书)
7. [配置变更与回滚](#7-配置变更与回滚)
8. [验收与日常运维](#8-验收与日常运维)

## 1. 安装前检查

```bash
. /etc/os-release; printf '%s %s
' "$ID" "$VERSION_CODENAME"
dpkg --print-architecture
findmnt --mountpoint /data
dpkg -l docker.io docker-ce containerd containerd.io podman-docker
```

确认 `ubuntu noble`、数据盘和既有运行时。下文是全新主机安装，已有 Docker、Kubernetes 或 containerd 时先迁移和备份，不直接卸包。使用 Docker 官方 Noble 仓库中在支持范围内且通过测试的版本。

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

## 3. 配置内核参数

以下第 3 至 7 节在 `sudo -i` 后分步执行。先确认是 Docker 专用主机，并备份同名模块和 sysctl 文件；已有转发策略时先核对，不直接覆盖。

```bash
cat > /etc/modules-load.d/docker.conf << 'EOF'
overlay
br_netfilter
EOF

modprobe overlay
modprobe br_netfilter

cat > /etc/sysctl.d/99-docker.conf << 'EOF'
net.ipv4.ip_forward = 1
net.bridge.bridge-nf-call-iptables = 1
EOF

sysctl -p /etc/sysctl.d/99-docker.conf
```

---

## 4. 配置 daemon.json

以下完整配置仅用于新部署。先用 `findmnt --mountpoint /data` 确认数据盘，核对示例网段与实际路由不冲突。现有主机使用编辑器合并配置，不执行覆盖命令；数据迁移另行停机演练。使用 containerd 镜像存储的版本，先确认存储模式，不直接切换 `storage-driver`。公共镜像先经组织审批并验证。

```bash
mkdir -p /etc/docker /data/docker
chown root:root /data/docker
chmod 0711 /data/docker

if [ -f /etc/docker/daemon.json ]; then
  cp -a /etc/docker/daemon.json \
    "/etc/docker/daemon.json.bak.$(date +%Y%m%d%H%M%S)"
fi

cat > /etc/docker/daemon.json << 'EOF'
{
  "data-root": "/data/docker",
  "registry-mirrors": [
    "https://docker.m.daocloud.io",
    "https://docker.xuanyuan.me",
    "https://docker.1ms.run",
    "https://ccr.ccs.tencentyun.com"
  ],
  "exec-opts": ["native.cgroupdriver=systemd"],
  "storage-driver": "overlay2",
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "100m",
    "max-file": "10"
  },
  "live-restore": true,
  "default-ulimits": {
    "nofile": {
      "Name": "nofile",
      "Hard": 65536,
      "Soft": 65536
    }
  },
  "bip": "172.30.255.1/24",
  "default-address-pools": [
    {
      "base": "172.30.0.0/16",
      "size": 24
    }
  ]
}
EOF

chown root:root /etc/docker/daemon.json
chmod 0644 /etc/docker/daemon.json
dockerd --validate --config-file=/etc/docker/daemon.json
```

主配置约定：

| 配置 | 固定值 |
| --- | --- |
| Docker 数据目录 | `/data/docker` |
| 存储驱动 | `overlay2` |
| cgroup 驱动 | `systemd` |
| 日志驱动 | `json-file` |
| 单个日志文件上限 | `100m` |
| 日志文件保留数 | `10` |
| `docker0` 网段 | `172.30.255.0/24` |
| 自定义网络地址池 | `172.30.0.0/16`，按 `/24` 分配 |

公共镜像地址仅作示例，按组织批准的镜像地址填写。

---

## 5. 启动 Docker

仅当 Docker 的数据目录配置为 `/data/docker` 时，添加下面的挂载保护。先执行 `findmnt --mountpoint /data -o SOURCE,TARGET,FSTYPE`，确认 `/data` 已挂载到预期数据盘。如果没有输出或来源不对，先停在这里，不要直接挂盘或重启 Docker。

```bash
sudo mkdir -p /etc/systemd/system/docker.service.d
sudo vim /etc/systemd/system/docker.service.d/10-data-mount.conf
```

如果已有挂载依赖的 drop-in，先核对并更新原文件，不重复配置。写入：

```ini
[Unit]
RequiresMountsFor=/data/docker
AssertPathIsMountPoint=/data
```

保存后重新加载 systemd 配置，不会重启 Docker：

```bash
sudo systemctl daemon-reload
systemctl show docker.service -p DropInPaths
systemctl cat docker.service
```

`DropInPaths` 应列出 `10-data-mount.conf`（或更新的原文件），`systemctl cat` 应显示上面的两条设置。未通过先检查文件，不要重启。

```bash
sudo systemctl enable docker.service
systemctl is-active docker.service
```

如果服务已经是 `active`，不必为验证挂载配置立即重启；挂载保护在下次启动时检查。首次启动用 `sudo systemctl start docker.service`，需要重启时安排维护窗口。

---

## 6. 配置私有仓库证书

没有企业私有仓库时跳过本节。使用企业私有 CA 时：

```bash
REGISTRY='harbor.example.com'

mkdir -p "/etc/docker/certs.d/${REGISTRY}"
cp harbor-ca.crt "/etc/docker/certs.d/${REGISTRY}/ca.crt"
chown root:root "/etc/docker/certs.d/${REGISTRY}/ca.crt"
chmod 0644 "/etc/docker/certs.d/${REGISTRY}/ca.crt"

systemctl restart docker
```

仓库使用非默认端口时，目录名必须包含端口，例如：

```text
/etc/docker/certs.d/harbor.example.com:8443/ca.crt
```

生产仓库使用 HTTPS，不在 `daemon.json` 中配置 `insecure-registries`。

---

## 7. 配置变更与回滚

变更前备份：

```bash
mkdir -p /data/backup/docker
cp -a /etc/docker/daemon.json \
  "/data/backup/docker/daemon.json.$(date +%Y%m%d%H%M%S)"
```

修改后校验并重启：

```bash
vim /etc/docker/daemon.json
dockerd --validate --config-file=/etc/docker/daemon.json
systemctl restart docker
```

配置异常时恢复最近一次备份：

```bash
cp -a /data/backup/docker/daemon.json.实际时间戳 \
  /etc/docker/daemon.json

dockerd --validate --config-file=/etc/docker/daemon.json
systemctl restart docker
```

修改 `bip` 或 `default-address-pools` 会影响现有容器网络，必须在维护窗口执行并重建相关网络。

---

## 8. 验收与日常运维

不要开放未认证的 Docker API。发布端口应限定绑定地址，不能只依赖 UFW。containerd 数据路径需单独核对；日志默认值只影响新建容器。

### 8.1 验收引擎和 Compose

```bash
sudo systemctl is-enabled docker.service
sudo systemctl is-active docker.service
sudo systemctl is-active containerd.service
sudo docker version
sudo docker compose version
sudo docker info --format '{{.DockerRootDir}} {{.Driver}} {{.LoggingDriver}}'
```

确认 Docker 已启用且两个服务均为 `active`，存储路径和日志驱动符合预期。将下列镜像地址及摘要替换为已批准的值。Compose 检查在项目目录执行。

```bash
sudo docker run --rm 镜像@sha256:摘要
sudo docker compose config -q
sudo docker compose ps
sudo ss -lntup
```

从允许和不允许访问的来源分别测试发布端口。上线前验证卷备份、隔离恢复和重启后的应用健康检查。

### 8.2 日常检查

```bash
sudo docker ps -a
sudo docker system df
sudo docker network ls
sudo docker volume ls
sudo journalctl -u docker -b --no-pager -n 80
```

排障时先确认容器状态、日志和磁盘占用，不直接清理卷或重建有数据的容器。在项目目录用 `sudo docker compose logs --tail=100` 查看应用日志。

### 8.3 升级和回退

升级前记录软件包版本，备份 Compose 配置、`daemon.json` 和业务数据，并确认备份可恢复。

```bash
dpkg-query -W docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
apt-cache madison docker-ce
```

按第 2 节选择已经验证的完整包版本，在维护窗口升级，再执行第 8.1 节。仅配置错误时，先恢复备份，再校验、重启和复验：

```bash
sudo dockerd --validate --config-file=/etc/docker/daemon.json
sudo systemctl restart docker.service
sudo docker info
```

引擎或镜像需要降级时，先确认旧版本与已写入的数据格式兼容；不兼容时使用升级前备份恢复。

## 参考资料

- [Docker Engine Ubuntu 安装](https://docs.docker.com/engine/install/ubuntu/)
