# 常见问题

## 扫描媒体库很慢

先检查 [路径映射](https://github.com/Ferrymania/nook/wiki/Paths-and-Libraries)，确认容器可以访问媒体目录，数据库连接正常。网盘扫描还受远端接口限速和目录规模影响。

开启刮削时自动探测技术信息会额外读取视频，尤其是网盘资源；该开关默认关闭，可在对应媒体库的刮削设置中确认。常用列表由进程内缓存加速，可在系统设置中检查内存预算；多实例分别维护自己的缓存。

## 文件没有出现在媒体库里

在「管理媒体库」确认来源目录使用的是容器内路径。文件如果仍在下载目录，可通过「文件管理」移动或链接到媒体库来源，再手动执行扫描。文件操作需要对应的目录权限。

115 云下载完成后，文件留在所选的网盘暂存目录。同步前请在网盘中将成品放入 STRM 同步范围，详见 [网盘与 Telegram](https://github.com/Ferrymania/nook/wiki/Cloud-and-Telegram)。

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

确认服务器地址、端口和协议正确，使用 Nook 账号登录。默认 Docker 地址是 `http://服务器IP:18080`。使用初始管理员账号时，先在网页上完成默认密码修改。

通过反代部署时核对外部 URL 与 HTTPS 转发头，确认客户端可访问对外地址。服务刚更新后可先检查容器状态与日志：

```bash
docker compose ps
docker compose logs --tail=100 nook
```

若兼容客户端可以登录但网页显示没有访问权限，请检查管理员在「用户管理 → 用户权限」中设置的网页访问开关。

使用 Emby 兼容客户端复现后，可检查部署目录中 `./data/logs/emby-compat.log` 的请求路径与 HTTP 状态。要判断图片、续播等具体功能，还需核对客户端行为和实际返回内容。

仍无法定位时，按 [贡献规范](https://github.com/Ferrymania/nook/blob/main/CONTRIBUTING.md) 提交部署方式、复现步骤、版本和脱敏日志。
