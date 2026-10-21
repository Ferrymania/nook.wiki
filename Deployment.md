# 部署指南

## 选择部署方式

推荐 Docker Compose。每份模板都可独立使用，不要叠加多个 `-f`。

| 场景 | 模板 | 组件 |
| --- | --- | --- |
| 没有 PostgreSQL | [docker-compose.yml](https://github.com/Ferrymania/nook/blob/main/docker-compose.yml) | Nook + PostgreSQL |
| 已有 PostgreSQL | [docker-compose.external-postgres.yml](https://github.com/Ferrymania/nook/blob/main/docker-compose.external-postgres.yml) | 只启动 Nook，连接已有数据库 |
| 需要 Redis 热缓存 | [docker-compose.standard.yml](https://github.com/Ferrymania/nook/blob/main/docker-compose.standard.yml) | Nook + PostgreSQL + Redis |

镜像为 `ghcr.io/ferrymania/nook:latest`，支持 Linux amd64 / arm64。模板直接在 YAML 中配置，无需额外创建 `.env`。

## 没有 PostgreSQL

```bash
mkdir -p nook && cd nook
curl -fsSL https://raw.githubusercontent.com/Ferrymania/nook/main/docker-compose.yml -o docker-compose.yml
```

按需修改 `volumes` 左侧的宿主机目录，再启动：

```bash
docker compose up -d
```

默认使用部署目录中的 `./media`、`./downloads`；不存在时由 Docker Compose 创建。已有文件需映射自己的真实目录，详见 [路径与媒体库](https://github.com/Ferrymania/nook/wiki/Paths-and-Libraries)。

浏览器访问 `http://服务器IP:18080`，初始账号为 `admin` / `admin123`，首次登录后修改密码。应用数据在 `./data`，PostgreSQL 主库在 `./postgres`，两者均应保留和备份。

## 已有 PostgreSQL

下载外部数据库模板并保存为部署目录中的 `docker-compose.yml`：

```bash
mkdir -p nook && cd nook
curl -fsSL https://raw.githubusercontent.com/Ferrymania/nook/main/docker-compose.external-postgres.yml -o docker-compose.yml
```

数据库与用户需事先创建。修改 YAML 中的连接参数：

```yaml
NOOK_DATABASE_TYPE: postgres
NOOK_DATABASE_DSN: "postgres://数据库用户:数据库密码@数据库地址:5432/数据库名?sslmode=disable"
```

- 数据库在宿主机：使用 `host.docker.internal`，模板已配置宿主机网关。
- 数据库在其他服务器：使用实际 IP 或域名，并允许 Nook 容器连接。
- 数据库在其他 Docker 容器：按模板末尾的注释加入同一个网络，地址使用数据库服务名。
- `127.0.0.1` 指向 Nook 容器自身，不能用于连接宿主机 PostgreSQL。

用户名、密码中的特殊字符需要 URL 编码，`sslmode` 按实际数据库要求设置。填写完成后执行 `docker compose up -d`。

外部 PostgreSQL 的备份由原部署管理；Nook 的 `./data` 仍需保留。若数据库原本就在旧 Nook / MeBox 的同一份 Compose 中，继续保留原服务、连接参数和数据挂载即可，不必拆分。

## 可选 Redis

多用户访问、Emby 客户端频繁刷新或首页/列表请求较多时，可选择 `docker-compose.standard.yml`。Redis 是可重建的热缓存，不替代 PostgreSQL。

已有安装切换模板前，保留原数据库参数和数据目录，避免启动到一个新的空库。详见 [更新与备份](https://github.com/Ferrymania/nook/wiki/Updates-and-Backups)。

## 二进制部署

从 [Releases](https://github.com/Ferrymania/nook/releases) 下载对应系统和架构的压缩包，解压后运行 `nook` / `nook.exe`。发布平台包括 Linux amd64/arm64、Windows amd64/arm64、macOS arm64。

二进制内嵌网页资源，仍需配置 PostgreSQL；服务默认端口为 `8080`。FFmpeg / FFprobe 不随单文件程序打包，可在系统设置中指定路径、自动检测或下载安装。Docker 镜像内已安装这两个工具。

Windows 程序启动后常驻系统托盘；菜单支持打开网页、查看日志、重启和退出。[开发与构建](https://github.com/Ferrymania/nook/wiki/Development) 包含源码构建步骤。
