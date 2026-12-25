# unihub

基于 [uniface](https://github.com/solo-kingdom/uniface) 的数据源管理与查询工具：用一个 Web 控制台统一管理 Redis、BoltDB、Aerospike 等数据源，浏览和读写 key，构建为单一 Go 二进制。

## 功能

- **数据源管理**：类型（`kv` / `config`）与实现两层模型，支持创建、更新、删除与连接测试；元数据持久化在 BoltDB 文件 `data/unihub-meta.db`。
- **数据浏览与操作**：按 glob 模式搜索 key、随机取 key、查询 / 判断存在 / 写入 / 删除数据。
- **Aerospike 增强**：命名空间列表查询、节点元信息展示、ScanAll 示例采样与按 key 直接查询。
- **Web 控制台**：React + Ant Design + Vite，构建产物通过 `embed` 内嵌进二进制，部署时只需一个可执行文件。
- **单二进制交付**：`CGO_ENABLED=0` 静态构建，无运行时前端依赖。

## 快速开始

需要 Go 1.24+、Node.js 20+。

```bash
# 1. 安装前端依赖（仅首次）
make frontend

# 2. 构建：先打包 web/dist，再编译内嵌静态资源的二进制
make build
# 跳过前端构建（要求 web/dist 已存在）：make build SKIP_FRONTEND=1

# 3. 启动，默认监听 :8080
./bin/unihub
# 指定端口：./bin/unihub --port 9090  或  PORT=9090 ./bin/unihub
```

开发模式（后端 `go run` + Vite 热更新）：

```bash
make build-frontend   # embed 要求 web/dist 存在，首次需先构建一次
make dev
```

打开 `http://localhost:5173` 访问控制台，`/api` 请求由 Vite 代理到后端的 `:8080`。

## 测试与检查

```bash
make test                    # go test ./...
cd web && npm run lint       # 前端 ESLint
```

## API

所有接口位于 `/api/v1` 下，返回 JSON；下表路径省略 `/api/v1` 前缀。

| 方法与路径 | 说明 |
| --- | --- |
| `GET /health` | 健康检查 |
| `GET /datasource-types` | 数据源类型及其实现列表 |
| `GET /datasources` | 数据源列表，可按 `typeId` / `implId` 过滤 |
| `POST /datasources` | 创建数据源 |
| `POST /datasources/test` | 测试尚未保存的连接配置 |
| `GET /datasources/{name}` | 数据源详情 |
| `PUT /datasources/{name}` | 更新数据源配置 |
| `DELETE /datasources/{name}` | 删除数据源 |
| `POST /datasources/{name}/test` | 测试已保存数据源的连接 |
| `POST /datasources/aerospike/namespaces` | 按 host/port 查询 Aerospike 命名空间 |
| `GET /datasources/{name}/aerospike/meta` | Aerospike 节点元信息 |
| `GET /datasources/{name}/aerospike/sample` | Aerospike 示例数据采样 |
| `GET /datasources/{name}/keys?pattern=` | 列出 / 按 glob 模式搜索 key |
| `GET /datasources/{name}/keys/random` | 随机取一个 key |
| `GET /datasources/{name}/data?key=` | 读取数据 |
| `HEAD /datasources/{name}/data?key=` | 判断 key 是否存在 |
| `PUT /datasources/{name}/data` | 写入数据，JSON 请求体 `{"key":"...","value":...}` |
| `DELETE /datasources/{name}/data?key=` | 删除数据 |

## 数据源支持

| 类型 | 实现 | 状态 |
| --- | --- | --- |
| `kv` | Redis | 已支持读写、列表、删除 |
| `kv` | BoltDB | 已支持读写、列表、删除 |
| `kv` | Aerospike | 已支持读写、命名空间 / 元信息 / 采样与按 key 查询；不支持全量 key 列表与随机 key |
| `config` | Consul | 已注册实现与连接测试，尚未接入数据读写 |

类型与实现的注册表在 `internal/model/registry.go`，按 uniface 接口人工同步。

## 目录结构

```text
main.go                 HTTP 路由、中间件与静态资源服务入口
embed.go                内嵌 web/dist 的 embed 声明
internal/handler/       HTTP handler
internal/service/       业务逻辑（数据源管理、数据读写）
internal/model/         数据模型与类型 / 实现注册表
internal/store/         元数据存储、连接缓存、uniface 适配
web/                    React + Ant Design + Vite 控制台
openspec/               规格与变更记录
```

## 说明

- 元数据默认写入当前工作目录的 `data/unihub-meta.db`，启动前需保证 `data/` 可写。
- 服务无内置鉴权，且默认监听全部网卡；只应部署在可信网络中。
- 许可证：[MITNC-1.1](LICENSE)（MIT + No Capture License）。
