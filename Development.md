# 开发与构建

## 环境

后端使用 Go 1.26、Gin、GORM 和 PostgreSQL，热缓存使用进程内存。前端使用 React、Vite、TypeScript、Tailwind CSS 4 和 Zustand。

Node.js 版本以仓库的 `.nvmrc` 为准，当前使用 24.22.1。使用 nvm 时，可在仓库根目录运行 `nvm install` 和 `nvm use`。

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

后端默认使用 `http://127.0.0.1:18080`，前端开发服务使用 `http://127.0.0.1:3000`。Vite 把 `/api` 请求代理到后端。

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

## 本地构建

构建前先完成前端打包。可以使用 `go build -o nook ./cmd/server` 构建用于本地验证的程序，或通过仓库的 Dockerfile 构建镜像。

## CI 与发布

PR CI 包含 Go 静态检查、构建、独立 PostgreSQL 测试、前端依赖审计、前端构建与回归测试，以及 Compose 模板检查。

`main`、版本标签或手动触发正式发布时，Build & Publish 先运行同一套 CI，并使用通过验证的提交构建 Linux amd64/arm64 Docker 镜像。镜像包含网页资源、FFmpeg 和 FFprobe。GitHub Releases 提供版本记录与更新说明。服务器更新由部署者执行。

分支、提交信息与 PR 规范见 [CONTRIBUTING.md](https://github.com/Ferrymania/nook/blob/main/CONTRIBUTING.md)，具体兼容修复与打包说明见 [维护说明](https://github.com/Ferrymania/nook/blob/main/docs/fork-media-fixes.md)。
