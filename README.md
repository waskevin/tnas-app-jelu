# Jelu for TerraMaster TOS

TOS 应用仓库说明：Jelu 的容器化部署与应用中心打包准备。

## 应用简介

Jelu 是一个自托管书籍收藏和待读清单管理器，支持封面、导入和阅读进度。

- 上游项目：https://bayang.github.io/jelu-web
- Docker 镜像：wabayang/jelu:0.88.4
- 项目仓库：https://github.com/waskevin/tnas-app-jelu

## 双架构支持

本项目按双架构准备，目标平台为：

- linux/amd64（x86_64）
- linux/arm64（aarch64）

镜像版本固定为 0.88.4，不使用 latest。发布前应分别在 amd64 与 arm64 节点完成镜像拉取和启动检查。

## Docker 运行示例

```bash
docker run -d --name jelu --restart unless-stopped -e TZ=Asia/Shanghai wabayang/jelu:0.88.4
```

官方 Docker 示例使用容器端口 11111，并分别挂载 `/config`、`/database`、`/files/images` 和 `/files/imports`；本 TOS 包映射宿主端口 10039，并持久化上述目录。

## 配置与数据

- 配置项以官方镜像文档为准。
- 不在仓库、镜像或 compose 文件中写入密码、令牌和私钥。
- 数据卷使用持久化目录，卸载时按用户选择保留或删除。

## 合规与维护

- 来源：上游项目和 Docker Hub 镜像。
- 版本：固定版本标签，变更时更新说明。
- 权限：默认不使用 privileged 和 host network。
- 许可证：以 Jelu 上游项目许可证为准。
- 本仓库仅包含 TerraMaster 应用说明与打包准备文件，不代表已提交 TerraMaster 审核。

## 相关链接

- 上游：https://bayang.github.io/jelu-web
- 镜像：https://hub.docker.com/r/wabayang/jelu


## 仓库文件

- README.md：项目说明与双架构部署说明。
- pp-metadata.json：镜像、版本和架构元数据。
- docker-compose.yml：基础容器启动示例。
