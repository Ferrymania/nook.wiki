# 开发与构建

## 环境

后端使用 Go 1.26、Gin、GORM 和 PostgreSQL，热缓存使用进程内存。前端使用 React 18、Vite、TypeScript、Tailwind CSS 和 Zustand。

Node.js 版本使用仓库 `.nvmrc`（当前为 20.19.0）；前端支持 `^20.19.0 || >=22.12.0`。

## 本地运行

后端通过 `go:embed` 嵌入 `web/dist`，Go 编译前必须先构建前端：

```bash
npm --prefix web ci
npm --prefix web run build
```

配置开发用 PostgreSQL 后启动后端：

```bash
export NOOK_DATABASE_DSN='postgres://数据库用户:数据库密码@127.0.0.1:5432/开发数据库?sslmode=disable'
go run ./cmd/server
```

另开终端启动前端开发服务：

```bash
npm --prefix web run dev
```

后端默认 `http://127.0.0.1:8080`，前端开发服务为 `http://127.0.0.1:3000`，Vite 把 `/api` 代理到后端。

## 测试

数据库集成测试通过 `NOOK_TEST_POSTGRES_DSN` 连接独立测试库，每项测试使用独立 schema。不要使用生产数据库；未设置测试 DSN 时数据库集成测试会跳过。

临时 PostgreSQL 示例：

```bash
docker run -d --rm --name nook-test-postgres -p 127.0.0.1:15433:5432 --tmpfs /var/lib/postgresql/data -e POSTGRES_PASSWORD=nook-test -e POSTGRES_DB=nook_test postgres:16-alpine
docker exec nook-test-postgres pg_isready -U postgres -d nook_test
```

等待上面的健康检查返回可连接后，初始化扩展并运行检查：

```bash
docker exec nook-test-postgres psql -U postgres -d nook_test -c 'CREATE EXTENSION IF NOT EXISTS pg_trgm WITH SCHEMA public'
export NOOK_TEST_POSTGRES_DSN='postgres://postgres:nook-test@127.0.0.1:15433/nook_test?sslmode=disable'
go vet ./...
go build ./...
go test ./...
npm --prefix web run build
git diff --check
```

完成后执行 `docker stop nook-test-postgres` 关闭本例临时实例。

## 二进制构建

构建前先完成前端打包。普通构建示例：

```bash
go build -o nook ./cmd/server
```

Windows 本地打包：

```powershell
.\scripts\build-windows.ps1 -Version dev
```

Windows 程序使用项目 Logo，启动不显示控制台窗口，常驻系统托盘。托盘菜单支持打开网页、切换开机自启、查看日志、重启或退出。

## CI 与发布

PR CI 包含 Go 静态检查、构建、独立 PostgreSQL 测试、前端构建与回归测试，以及 Compose 模板检查。

main、版本 tag 或手动发布都会先通过同一套 CI，测试和构建固定使用同一提交。随后生成 amd64/arm64 Docker 镜像、Release 和 Linux amd64/arm64、Windows amd64、macOS arm64 二进制。镜像与单文件程序都含网页资源。

应用二进制不内嵌 FFmpeg / FFprobe；Docker 镜像会安装这些工具。自动发布不会连接服务器更新容器。

分支、提交信息与 PR 规范见 [CONTRIBUTING.md](https://github.com/Ferrymania/nook/blob/main/CONTRIBUTING.md)，具体兼容修复与打包说明见 [维护说明](https://github.com/Ferrymania/nook/blob/main/docs/fork-media-fixes.md)。
