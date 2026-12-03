# Ubuntu 24.04 Nexus Repository 3.94.1 单体 Docker 部署手册

基线：外置 PostgreSQL 17、Compose v2、宿主机 `127.0.0.1:18082`、Nginx HTTPS 入口。先完成 [Docker](Docker生产级安装配置运维手册.md)和[数据盘](新增数据盘挂载教程.md)配置。确认当前 Nexus 版本支持外置 PostgreSQL、所用版本和架构；标签用于对照，生产验收后记录镜像摘要。已有库不走全新初始化流程。

## 1. 安装前检查与镜像

```bash
findmnt --mountpoint /data
sudo docker compose version
sudo ss -lntp
sudo docker pull postgres:17.10-bookworm
sudo docker pull sonatype/nexus3:3.94.1-ubi
sudo docker image inspect --format '{{json .RepoDigests}}' postgres:17.10-bookworm sonatype/nexus3:3.94.1-ubi
```

核对数据盘、监听、架构与摘要。任何镜像不可获取或不兼容时停止，不改用 `latest`。使用组织批准的摘要替换下文两个镜像标签。

## 2. 数据目录、凭据和 Compose

新实例运行，以下命令创建 Nexus 目录（官方镜像非 root 用户 UID 200）和仅 root 可读的秘密目录。PostgreSQL 示例采用命名卷；执行 `sudo docker info` 确认该卷所在 Docker 存储实际有空间，不能仅检查 `/data`。

```bash
sudo install -d -o root -g root -m 0755 /data/module/nexus
sudo install -d -o root -g root -m 0700 /data/module/nexus/secrets
sudo install -d -o 200 -g 200 -m 0750 /data/module/nexus/data /data/module/nexus/data/etc /data/module/nexus/data/etc/fabric
```

仅首次初始化执行下列代码。生成的两个独立密码分别给 PostgreSQL 管理员和 Nexus 业务角色，并创建官方 PostgreSQL 镜像首次启动使用的 SQL 初始化脚本。已有数据库卷时该脚本不会再执行；密码轮换按数据库流程处理。

```bash
sudo bash <<'SETUP'
set -euo pipefail
umask 077
set -o noclobber
base=/data/module/nexus
openssl rand -hex 32 > "$base/secrets/pg-admin"
pass=$(openssl rand -hex 32)
cat > "$base/secrets/10-nexus.sql" <<SQL
CREATE ROLE nexus LOGIN PASSWORD '$pass';
CREATE DATABASE nexus OWNER nexus;
\c nexus
CREATE SCHEMA nexus AUTHORIZATION nexus;
SQL
cat > "$base/data/etc/fabric/nexus-store.properties" <<PROPS
username=nexus
password=$pass
jdbcUrl=jdbc:postgresql://postgresql:5432/nexus?currentSchema=nexus
PROPS
chown 200:200 "$base/data/etc/fabric/nexus-store.properties"
# PostgreSQL 镜像以 postgres 用户运行初始化脚本，文件必须可读。
uid=$(docker run --rm --entrypoint id postgres:17.10-bookworm -u postgres)
gid=$(docker run --rm --entrypoint id postgres:17.10-bookworm -g postgres)
chown "$uid:$gid" "$base/secrets/pg-admin" "$base/secrets/10-nexus.sql"
SETUP
```

此示例针对默认无 userns 重映射的 Docker。如启用了 rootless 或 userns，先确认宿主机映射，不照搬 UID。用 `sudoedit /data/module/nexus/compose.yml` 写入：

```yaml
services:
  postgresql:
    image: postgres:17.10-bookworm
    environment:
      POSTGRES_PASSWORD_FILE: /run/secrets/pg-admin
    volumes:
      - pgdata:/var/lib/postgresql/data
      - ./secrets/pg-admin:/run/secrets/pg-admin:ro
      - ./secrets/10-nexus.sql:/docker-entrypoint-initdb.d/10-nexus.sql:ro
    healthcheck:
      test: ["CMD", "pg_isready", "-h", "127.0.0.1", "-d", "nexus", "-U", "nexus"]
      interval: 10s
      timeout: 5s
      retries: 12
  nexus:
    image: sonatype/nexus3:3.94.1-ubi
    depends_on:
      postgresql:
        condition: service_healthy
    volumes:
      - ./data:/nexus-data
    ports:
      - "127.0.0.1:18082:8081"
volumes:
  pgdata:
```

## 3. 启动、挂载依赖与 HTTPS

为避免 Docker 在数据盘未挂载时直接自动启动这些容器，示例不设容器自动重启策略。将下面单元写入 `/etc/systemd/system/nexus-stack.service`，由 systemd 管理整个 Compose 项目：

```ini
[Unit]
AssertPathIsMountPoint=/data
Description=Nexus Compose stack
Requires=docker.service
After=docker.service
RequiresMountsFor=/data/module/nexus

[Service]
Type=oneshot
RemainAfterExit=yes
WorkingDirectory=/data/module/nexus
ExecStart=/usr/bin/docker compose up -d --wait --wait-timeout 300
ExecStop=/usr/bin/docker compose stop

[Install]
WantedBy=multi-user.target
```

```bash
sudo docker compose -f /data/module/nexus/compose.yml config -q
sudo systemd-analyze verify /etc/systemd/system/nexus-stack.service
sudo systemctl daemon-reload
sudo systemctl enable --now nexus-stack
sudo docker compose -f /data/module/nexus/compose.yml ps
curl -fsS http://127.0.0.1:18082/service/rest/v1/status
```

`--wait` 对没有健康检查的 Nexus 只等容器运行；HTTP 状态接口才验证应用就绪。失败查 Compose 日志，不要删除数据库卷重试。按 [Nginx 手册](Nginx1.31单体生产级配置部署手册.md)配置 HTTPS，按制品大小设置上传限制。首次登录在受控环境中读取 `/data/module/nexus/data/admin.password`，设新密码、确认匿名权限、建立最小权限用户，再用客户端完成一次上传和下载。

## 4. 备份及恢复

停 Nexus 写入后，使用 Compose `exec -T postgresql pg_dump -U postgres -Fc nexus` 导出数据库，单独保留角色、Nexus 数据/Blob、配置和密钥，作为同一恢复点并限制访问。恢复演练使用隔离的同版本实例，先建角色，再恢复数据库和对应 Blob，核对仓库及制品摘要。避免 `docker compose down -v`；它会删除命名卷。应用内部的仓库管理和 Maven 客户端配置可参考[现有 Nexus 手册](../centos7.9/Nexus3.94.1单体生产级Docker配置部署手册.md)第 11–12 节，不使用该文的宿主机命令。
