# 更新与备份

## 检查新版本

网页「系统设置 → 关于」会自动检查最新正式版本，展示更新说明，支持手动检查与复制更新命令。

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
| PostgreSQL | 媒体索引、用户、观看进度等主数据；默认模板在 `./postgres`，外部数据库在原部署处管理 |
| 媒体与下载目录 | 实际文件，按自己的存储策略备份 |
| `./cache` | 图片与转码缓存，可重建 |

应用内数据库备份不能代替对配置、密钥和实际媒体文件的备份。PostgreSQL 需要一致性备份；直接复制数据目录前应停止数据库，或使用数据库备份工具。

阅读模块已移除。旧阅读表和文件升级后保留，但不再由应用提供阅读功能或纳入新逻辑备份；恢复旧逻辑备份时会跳过已退役的阅读表，恢复影视数据。

## 旧 Redis 部署迁移

Redis 移除改动见 [PR #34](https://github.com/Ferrymania/nook/pull/34)。升级到包含此改动的版本后，Nook 使用进程内缓存，旧 Redis 缓存可以重建，不涉及 PostgreSQL 主数据迁移。

若仍使用旧版部署文件：

1. 备份原 Compose 文件，保留 PostgreSQL 服务、连接参数、数据目录和 `./data` 挂载。
2. 移除旧 `redis` 服务及 Nook 的 `depends_on.redis`，删除 `NOOK_CACHE_REDIS_URL` / `NOOK_CACHE_REDIS_PREFIX` 等旧连接配置；配置文件中的旧缓存连接字段也可移除。
3. 用原有 Nook 服务名重建应用容器。只供 Nook 使用的旧 Redis 容器可在容器管理面板中停止；其他应用共用的 Redis 服务由其原部署继续管理。

新部署直接使用 [部署指南](https://github.com/Ferrymania/nook/wiki/Deployment) 中的两份模板。不要因替换模板而改动已有数据库凭据或数据挂载。

## 旧 Nook / MeBox 安装升级

旧 `MEBOX_*` 环境变量仍兼容，同时配置时 `NOOK_*` 优先。改名时不要把原 PostgreSQL 用户、数据库名、密码替换成新安装的默认值。

保留原数据库服务、DSN、数据挂载以及 `./data/.jwt_secret`。将 Compose 服务从 `mebox` 改成 `nook` 前，先停止原应用服务；数据库服务和数据卷继续使用原配置。

命名与媒体兼容变更见 [维护说明](https://github.com/Ferrymania/nook/blob/main/docs/fork-media-fixes.md)。

## 发布与服务器更新的区别

合并到 main 后，GitHub Actions 先运行完整 CI，通过后才发布 Docker 镜像、Release 和各平台二进制。这个流程不会自动连接你的服务器部署；镜像发布完成后仍需执行本页的更新步骤。
