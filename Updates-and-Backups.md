# 更新与备份

## 检查新版本

在网页「系统设置 → 关于」可以查看版本、检查更新、复制更新命令。此处也可以查看 PostgreSQL 连接、连接池和记录数，并手动刷新数据库状态。

检查由服务器访问 GitHub 完成，不需要 Docker socket。正常结果缓存 30 分钟；手动检查与失败重试间隔至少 1 分钟。开发版或不可识别版本会提示手动核对，网络失败不会显示为“已是最新版”。

## 更新 Docker 镜像

在原 Compose 文件所在目录执行：

```bash
docker compose pull nook
docker compose up -d --no-deps nook
```

通过容器管理面板部署时，可在面板中拉取新镜像并重建 Nook 容器。更新后继续使用原有数据挂载与数据库连接参数。

日常更新只拉取 `nook` 服务，不要顺带升级 PostgreSQL 的基础镜像。数据库大版本升级应按数据库自身流程单独进行。

默认部署不挂载 Docker socket；网页提供版本提示和命令，镜像更新由部署者在服务器或容器面板执行。

## 哪些数据需要备份

| 数据 | 说明 |
| --- | --- |
| `./data` | 运行配置、JWT 密钥等；升级时保留 `.jwt_secret` |
| PostgreSQL | 媒体索引、用户、头像和观看进度等主数据。默认模板在 `./postgres`，外部数据库在原部署处管理 |
| 媒体与下载目录 | 实际文件，按自己的存储策略备份 |
| `./cache` | 图片与转码缓存，可重建 |

PostgreSQL 需要一致性备份。可运行 `pg_dump` 备份，或停止数据库后复制数据目录。配置、密钥和实际媒体文件需分别备份。

## 旧 Redis 部署迁移

Redis 移除改动见 [PR #34](https://github.com/Ferrymania/nook/pull/34)。升级到包含此改动的版本后，Nook 使用进程内缓存，旧 Redis 缓存可以重建，不涉及 PostgreSQL 主数据迁移。

若仍使用旧版部署文件：

1. 备份原 Compose 文件，保留 PostgreSQL 服务、连接参数、数据目录和 `./data` 挂载。
2. 移除旧 `redis` 服务及 Nook 的 `depends_on.redis`，删除 `NOOK_CACHE_REDIS_URL` / `NOOK_CACHE_REDIS_PREFIX` 等旧连接配置；配置文件中的旧缓存连接字段也可移除。
3. 用原有 Nook 服务名重建应用容器。只供 Nook 使用的旧 Redis 容器可在容器管理面板中停止；其他应用共用的 Redis 服务由其原部署继续管理。

新部署直接使用 [部署指南](https://github.com/Ferrymania/nook/wiki/Deployment) 中的两份模板。不要因替换模板而改动已有数据库凭据或数据挂载。

## 旧 Nook / MeBox 安装升级

旧 MeBox 部署须将环境变量改为当前支持的 `NOOK_*` 配置键，例如 `NOOK_DATABASE_DSN`。配置新键时继续使用原 PostgreSQL 用户、数据库名和密码。

保留原数据库服务、DSN、数据挂载以及 `./data/.jwt_secret`。将 Compose 服务从 `mebox` 改成 `nook` 前，先停止原应用服务；数据库服务和数据卷继续使用原配置。

命名与媒体兼容变更见 [维护说明](https://github.com/Ferrymania/nook/blob/main/docs/fork-media-fixes.md)。

## 发布与服务器更新的区别

合并到 `main` 后，GitHub Actions 先运行完整 CI，通过后发布 Docker 镜像和 GitHub Release 更新说明。镜像发布完成后，在服务器或管理面板执行本页的更新步骤。
