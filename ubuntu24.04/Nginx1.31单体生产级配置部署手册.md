# Ubuntu 24.04 Nginx 单体生产级配置部署手册（对照 1.31）

Ubuntu 自带 Nginx 与 CentOS 手册的上游 1.31 不是同一版本。默认采用有安全更新的 Noble 包；若明确要求 1.31，使用 NGINX 官方签名的 Noble 主线 APT 仓库，先确认 1.31 仍可获取、仍符合安全策略，再安装审批过的完整包版本。不能在两套包上混用布局。本页示例按 Ubuntu 自带包执行。

## 1. 安装与目录

```bash
sudo ss -lntp
sudo apt update
apt-cache policy nginx
sudo apt install nginx
nginx -v
sudo nginx -T
```

检查 80/443 占用、软件源和有效配置；安装可能启动默认站点，先用网络边界限制暴露。站点文件放到 `/etc/nginx/sites-available/`，由 `/etc/nginx/sites-enabled/` 软链接启用。日志在 `/var/log/nginx/`，服务为 `nginx.service`，Ubuntu 包通常以 `www-data` 运行工作进程。

### 必须使用上游 1.31 时

仅在全新主机选择此分支，不能先安装 Ubuntu 包再混装。按 [NGINX 官方 Linux 软件包说明](https://nginx.org/en/linux_packages.html#Ubuntu)核对签名密钥完整指纹和支持的架构；使用已验证的密钥生成 `/etc/apt/keyrings/nginx.gpg`。新建 `/etc/apt/sources.list.d/nginx-mainline.sources`：

```deb822
Types: deb
URIs: https://nginx.org/packages/mainline/ubuntu
Suites: noble
Components: nginx
Signed-By: /etc/apt/keyrings/nginx.gpg
```

运行 `sudo apt update` 和 `apt-cache madison nginx`。只有在能获取经审批的 1.31 补丁版时，才使用 `sudo apt install nginx=完整包版本` 安装。确认 `nginx -v` 和 `sudo nginx -T`；官方包默认使用 `/etc/nginx/conf.d/*.conf` 时，把下一节的站点写到 `/etc/nginx/conf.d/app.conf`，**跳过** `sites-enabled` 软链接命令，并核对工作进程账号和默认站点。镜像仓库若已移除该版本，不从来历不明的来源补装。

## 2. HTTPS 反代示例

把已签发证书放到受控路径，私钥仅授权 root；将下面配置写到 `/etc/nginx/sites-available/app.conf`，替换域名和证书。例中上游是本机 `18082`；先确认上游健康，不将代理地址暴露到公网。

```nginx
server {
    listen 443 ssl;
    server_name repo.example.com;
    ssl_certificate /etc/ssl/certs/repo.fullchain.pem;
    ssl_certificate_key /etc/ssl/private/repo.key;
    ssl_protocols TLSv1.2 TLSv1.3;
    location / {
        proxy_pass http://127.0.0.1:18082;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

```bash
sudo ln -s /etc/nginx/sites-available/app.conf /etc/nginx/sites-enabled/app.conf
sudo nginx -t
sudo systemctl reload nginx
curl -I https://repo.example.com/
```

先启用配置，再校验语法，成功才重载。从真实客户端验收证书、HTTP 响应和上传大小；按业务需求配置 `client_max_body_size` 和代理超时，避免全局放宽。若默认站点无用途，核对后仅移除其启用软链接，重新校验并重载。

## 3. 运维

备份站点、证书部署清单和包版本。故障时查 `sudo journalctl -u nginx -b`、`/var/log/nginx/error.log` 及上游健康，恢复旧配置后运行 `nginx -t` 并重载。证书续期和轮转也必须验证 HTTPS，不用 `-k` 跳过验收。
