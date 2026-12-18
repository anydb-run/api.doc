# 并发查询数据库版本

打开首页，查看 PostgreSQL 和 Valkey 返回的版本。原生服务和 Cloudflare Workers 共用[查询函数](https://github.com/anydb-run/api/blob/main/demo/src/api/home/home.mbt)和网页。

## 用本地测试库启动

安装 MoonBit、Bun、C 编译器和 Docker Compose。在仓库根目录执行以下命令。

```sh
bun install
cd demo
bun run docker dev
```

脚本启动[测试库](https://github.com/anydb-run/api/blob/main/demo/docker/docker-compose.yml)，等待就绪后把连接串传给原生服务。打开 [首页](http://127.0.0.1:18762/)，刷新即可重新查询。

按 Ctrl+C 停止服务。容器继续运行，可在同一目录切换到本地 Worker 或运行测试。

```sh
bun run docker dev:cf
bun run docker test
bun run docker down
```

数据库端口仅绑定本机。默认端口被占用时，在启动前设置 `PG_PORT` 和 `VK_PORT`。测试数据放在内存中，停止容器后清空。

## 连接已有数据库

跳过 Docker，在启动服务的终端设置连接串。

```sh
export PG_URL='postgres://user:password@127.0.0.1:5432/demo'
export VK_URL='valkey://:password@127.0.0.1:6379/0'
bun run dev
```

运行 `bun run dev:cf` 可用 workerd 预览。缺少配置或某个查询失败时，页面仍会显示另一端的结果。

## 调用过程

浏览器访问 `GET /`，页面加载后调用 `versions(5000)`。启动和构建时，[生成脚本](https://github.com/anydb-run/api/blob/main/demo/gen.js)调用 [hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) 扫描接口，生成服务端分发代码和浏览器客户端，再将网页打包进服务。

`PUT /home` 的请求参数和返回值都用 icode 编码。服务端并发执行 `SELECT version()` 和 `INFO server`，连接串只在服务端读取。

## 常用命令

- `./gen.js` 单独更新接口和网页。
- `bun run test` 运行[测试](https://github.com/anydb-run/api/tree/main/demo/test)，无需 Docker。
- `bun run build` 编译[原生服务](https://github.com/anydb-run/api/tree/main/demo/native)。
- `bun run build:cf` 打包 Worker，`bun run deploy:cf` 按[发布说明](https://github.com/anydb-run/api/tree/main/demo/cf)部署。
