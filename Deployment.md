# 部署指南

## 选择部署方式

Nook 通过 Docker Compose 部署。根据是否已有 PostgreSQL 选择一份模板独立使用。Windows 可在 Docker Desktop 的 Linux 容器模式下部署。

| 场景 | 模板 | 组件 |
| --- | --- | --- |
| 没有 PostgreSQL | [docker-compose.yml](https://github.com/Ferrymania/nook/blob/main/docker-compose.yml) | Nook + PostgreSQL |
| 已有 PostgreSQL | [docker-compose.external-postgres.yml](https://github.com/Ferrymania/nook/blob/main/docker-compose.external-postgres.yml) | 只启动 Nook，连接已有数据库 |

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

默认映射部署目录中的 `./media`，不存在时由 Docker Compose 创建。已有文件需映射自己的实际目录。如果还要在 Nook 中浏览下载目录，可单独配置挂载。详见 [路径与媒体库](https://github.com/Ferrymania/nook/wiki/Paths-and-Libraries)。

浏览器访问 `http://服务器IP:18080`，初始账号为 `admin` / `admin123`。使用默认密码登录后，须先修改密码才能进入系统或使用 Emby 兼容客户端。端口被占用时，可把映射改为 `19011:18080`，再访问宿主机的 19011 端口。

应用数据在 `./data`，PostgreSQL 主库在 `./postgres`，两者均应保留和备份。Docker 镜像已包含 FFmpeg 和 FFprobe，随镜像一起更新。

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

## 运行时缓存

JSON 与对象热缓存由每个 Nook 进程独立维护，默认共用 128 MB 内存预算，可在系统设置中调整。缓存按有效期刷新并按容量淘汰，重启后会按需重建；多实例不共享缓存。

图片与转码另有磁盘缓存策略，不计入这项 JSON / 对象内存预算。主数据仍保存在 PostgreSQL。

已有安装切换模板前，保留原数据库参数和数据目录。旧版部署的缓存切换步骤见 [更新与备份](https://github.com/Ferrymania/nook/wiki/Updates-and-Backups)。
