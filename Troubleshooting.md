# 常见问题

## 扫库或入库很慢

先检查 [路径映射](https://github.com/Ferrymania/nook/wiki/Paths-and-Libraries)，确认容器可以访问媒体目录，数据库连接正常。网盘扫描还受远端接口限速和目录规模影响。

开启刮削时自动探测技术信息会额外读取视频，尤其是网盘资源；该开关默认关闭，可在对应媒体库的刮削设置中确认。常用列表由进程内缓存加速，可在系统设置中检查内存预算；多实例分别维护自己的缓存。

## 下载目录没有自动整理

确认下载目录已通过 `volumes` 挂入 Nook，文件管理中设置的整理源使用容器内路径，执行计划已开启，运行用户对源与目标具有对应权限。

下载器与 Nook 尽量统一使用 `/downloads` 等容器路径；仅在使用旧路径前缀换算时才需额外核对 `NOOK_DOWNLOAD_*`。Nook 负责整理入库，qBittorrent 等下载器需自行部署。

## 硬链接失败：cross-device link

硬链接要求源和目标位于同一文件系统/子卷。跨盘、跨 btrfs 子卷或网盘挂载时改用复制或软链接，不是增加容器权限就能解决。

## 日志在哪里，保留多久

Docker 默认部署下，应用日志在宿主机 `./data/logs`，单文件上限 20 MB，每类最多保留 5 份轮转备份，轮转时清理超过 30 天的旧备份。

容器标准输出日志由 Docker 单独管理，Compose 模板限制为 `20m × 3`，与应用文件日志不是同一套轮转规则。

查看近期容器日志：

```bash
docker compose logs --tail=300 nook
```

需要详细排查时，在 Nook 服务的 `environment` 中临时添加：

```yaml
NOOK_LOGGING_LEVEL: debug
```

也可按需设置 `NOOK_LOGGING_MAX_SIZE_MB`、`NOOK_LOGGING_MAX_BACKUPS`、`NOOK_LOGGING_MAX_AGE_DAYS`。修改后执行：

```bash
docker compose up -d --no-deps nook
```

Docker 日志限制通过 `logging.options.max-size` / `max-file` 调整。问题排查完成后恢复原日志级别；提供日志时隐藏 Cookie、API Key、Token 和密码。

## 第三方播放器连不上

确认服务器地址、端口和协议正确，使用 Nook 账号登录。默认 Docker 地址是 `http://服务器IP:18080`，二进制默认端口为 `8080`。

通过反代部署时核对外部 URL 与 HTTPS 转发头，确认客户端可访问对外地址。服务刚更新后可先检查容器状态与日志：

```bash
docker compose ps
docker compose logs --tail=100 nook
```

仍无法定位时，按 [贡献规范](https://github.com/Ferrymania/nook/blob/main/CONTRIBUTING.md) 提交部署方式、复现步骤、版本和脱敏日志。
