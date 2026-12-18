# demo/cf

Backend example running binary RPC and captcha interfaces on Cloudflare Workers Wasm-GC, based on [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), probing PostgreSQL and Valkey nodes via `cloudflare:sockets` (does not host static files).

Dynamic requests enter MoonBit coroutines via a non-JSPI callback bridge, providing business routing and multi-node failover consistent with the native entry point.

For frontend integration testing (e.g., `Captcha.hix`), run `bun dev` in `~/rs/any/webc`, paired with `bun demo/cf/dev.js` which listens on port `18762` by default.

## Architecture and Reuse

- Cross-target probe adapter library [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): encapsulates `PG_URL` and `VK_URL` parsing and multi-node probing logic, shared by this example and [demo/native](https://github.com/anydb-run/api/tree/main/demo/native)
- Entry-point glue [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): registers `@cf_sock.init_cf_sockets()`, `@demo_db.register()`, and the routing factory during module initialization, and exports `cf_on` and `http_start` to the host
- Socket bridge entry [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): attaches `cloudflare:sockets` on top of the plain-HTTP bridge; [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) forwards requests directly to the bridge layer
- Shared scripts and test utilities: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) handles binary frame encoding/decoding and function identifier resolution; [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) assembles the `workerd` runtime directory; [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) provides a local mock service

## Performance and Size Optimization

- Inline SIMD128 instructions: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) enables [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) for `wasm` and `wasm-gc` targets, using `@simd` vector instructions to accelerate buffer byte retrieval
- Unified optimization presets: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) and [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) maintain the feature set supported by Cloudflare Workers, enabled by default via [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) and [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js)
- Balancing release trimming and debugging: Release builds enable `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz`, and `--strip-*` to strip debug sections; Debug builds use `-O1 -g` to retain debug symbols, and scripts support overriding the optimization level via `--opt`
- Link-time string optimization: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) enables `use-js-builtin-string` and `imported-string-constants`, combined with `wasm_esm_integration_builtins` to reduce string-bridge size

## Configuration

- Target Worker name: export `CF_NAME` in the local `demo/cf/conf/cf/CF.js`, or override it via the `CF_WORKER_NAME` environment variable; when not configured, it falls back to [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js)
- API credentials: export `CF_TOKEN` and `CF_ID` in `~/.config/token/cf.js`
- Database and cache detection: Set `PG_URL` and `VK_URL` in `demo/cf/conf/cf/env.js` or via environment variables. For multiple peer nodes, separate them with English commas. [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) will recognize them as `secret_text` and upload the binding

```sh
# Example connection string for multiple nodes
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## Running and Deployment

```sh
# Run end-to-end tests covering demo/native and demo/cf (validates SIMD128, RPC, captcha, and failover)
bun test ./demo/test.js

# Start the local workerd dev server (listens on http://127.0.0.1:18762 by default)
bun demo/cf/dev.js

# Build artifacts with both Debug and Release optimization levels
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# Package and optimize, then upload and deploy to Cloudflare Workers and run online verification
bun demo/cf/dist.js
```
