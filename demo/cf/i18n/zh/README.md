# 在 Cloudflare Workers 上运行

Worker 使用与[原生服务](https://github.com/anydb-run/api/tree/main/demo/native)相同的[业务代码](https://github.com/anydb-run/api/tree/main/demo/src)。[入口模块](https://github.com/anydb-run/api/blob/main/demo/cf/index.js) 把请求交给 MoonBit，并通过 `cloudflare:sockets` 连接 PostgreSQL 和 Valkey。

## 本地预览

在 `demo/` 下运行以下命令。

```sh
bun run dev:cf
```

默认监听 `127.0.0.1:18762`。可设置 `HOST` 和 `PORT`，也可用 `DEV_ADDR` 指定完整监听地址。

只需打包时，运行 `bun run build:cf`。压缩后的 JavaScript 模块和 Wasm 文件写入 `../_build/demo/cf/`。本地预览和线上发布使用相同的[打包配置](https://github.com/anydb-run/api/blob/main/demo/cf/stage.js)。

## 配置数据库

预览读取 `cf/conf/dev/env.js`，发布读取 `cf/conf/cf/env.js`。文件可选，按需导出连接串。

```js
// 本地预览示例
export const PG_URL = 'postgres://demo@127.0.0.1:5432/demo'
export const VK_URL = 'valkey://127.0.0.1:6379/0'
```

同名环境变量优先。发布前请检查当前终端的 `PG_URL` 和 `VK_URL`，脚本会将它们作为 `secret_text` 绑定上传。

## 发布

在 `~/.config/token/cf.js` 中导出 `CF_TOKEN` 和 `CF_ID`，或通过 `CF_CONFIG` 指向凭据文件。

默认发布目标为 `hix-demo`。可在 `cf/conf/cf/CF.js` 中导出 `CF_NAME`，或用优先级更高的 `CF_WORKER_NAME` 指定发布目标。

```sh
CF_WORKER_NAME=hix-demo bun run deploy:cf
```

脚本会上传 Worker，启用 `workers.dev` 地址，随后检查首页，并通过生成的客户端调用 `versions(5000)` 验证已配置的数据库。
