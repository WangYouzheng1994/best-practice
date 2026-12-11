# Ubuntu Server 24.04 LTS

> **Author:** 王有政<br>
> **编码:** UTF-8

本目录用于维护 Ubuntu Server 24.04 LTS 的服务器初始化和发行版专项生产实践。

## 日常运维与初始化

- [基本操作手册](基本操作手册.md)：网络命令替代、日常巡检、故障排查和生产服务器初始化清单。

- [Nano 操作手册](Nano操作手册.md)：编辑配置文件、保存退出、撤销重做和常用快捷键。

## 数据盘配置

- [新增数据盘挂载教程](新增数据盘挂载教程.md)：使用 GPT + ext4，不使用 LVM；涵盖 `fstab`、普通用户权限和已有挂载点迁移。
- [LVM 数据盘配置教程](LVM数据盘配置教程.md)：说明 GPT 与 LVM 的区别，以及逻辑卷创建、挂载和扩容。

## 生产配置手册

先完成生产环境初始化，再按节点角色选择内网增量配置和组件手册。部署前核对端口规划，按手册顺序执行并验收。

1. [生产环境初始化](Ubuntu24.04生产环境初始化手册.md)
2. [内网集群服务器增量配置](Ubuntu24.04内网集群服务器增量配置手册.md)
3. [服务器端口统一规划](服务器端口统一规划规范.md)
4. [Docker 安装、配置与运维](Docker生产级安装配置运维手册.md)
5. [Nginx 单体部署（对照 1.31）](Nginx1.31单体生产级配置部署手册.md)
6. [Nexus 3.94.1 Docker 部署](Nexus3.94.1单体生产级Docker配置部署手册.md)
7. [MySQL 8.4 单体部署](MySQL8.4单体生产级配置部署手册.md)
8. [Redis 7.2 单体部署](Redis7.2单体生产级配置部署手册.md)
9. [Redis 7.2 主从部署](Redis7.2主从生产级配置部署手册.md)
10. [Redis 7.2 Cluster 部署](Redis7.2Cluster生产级配置部署手册.md)
11. [TDengine TSDB-OSS 3.4 单体部署](TDengine3.4OSS单体生产级配置部署手册.md)

## 版本定位

- Ubuntu Server 24.04 LTS 可以免费使用，Ubuntu Pro 和商业技术支持另行付费。
- Ubuntu 24.04 LTS 提供 5 年标准安全维护，启用 Ubuntu Pro 后可以延长支持周期。
- 本目录只维护 24.04 LTS 系列；部署时应使用仍在支持期内并经过验证的更新版本。
- 云原生、Kubernetes、AI/GPU 和公有云场景优先评估 Ubuntu Server 24.04 LTS。
- Ubuntu 不属于国产化操作系统，正式国产化项目不应将其作为国产操作系统申报。

Ubuntu 使用 DEB/APT 软件生态，不能直接照搬 Rocky Linux、openEuler 或 CentOS 的 RPM/DNF/YUM 安装步骤；只有发行版相关操作存在差异时，组件文档才放入本目录。
