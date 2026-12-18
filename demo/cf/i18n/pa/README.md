# demo/cf

[hix/core](https://github.com/anydb-run/api/tree/main/hix/core) 'ਤੇ ਆਧਾਰਿਤ, Cloudflare Workers Wasm-GC ਉੱਤੇ ਬਾਈਨਰੀ RPC ਤੇ ਕੈਪਚਾ ਇੰਟਰਫੇਸ ਚਲਾਉਣ ਵਾਲਾ ਬੈਕਐਂਡ ਉਦਾਹਰਨ, ਅਤੇ `cloudflare:sockets` ਰਾਹੀਂ PostgreSQL ਤੇ Valkey ਨੋਡਾਂ ਨੂੰ ਡਿਟੈਕਟ ਕਰਦਾ ਹੈ (ਸਥਿਰ ਫ਼ਾਈਲਾਂ ਹੋਸਟ ਨਹੀਂ ਕਰਦਾ)।

ਡਾਇਨਾਮਿਕ ਰਿਕਵੇਸਟਾਂ ਨੂੰ ਗੈਰ-JSPI ਕਾਲਬੈਕ ਬ੍ਰਿਜ ਰਾਹੀਂ MoonBit ਕੋਰੂਟੀਨਾਂ ਵਿੱਚ ਪਾਸ ਕੀਤਾ ਜਾਂਦਾ ਹੈ, ਜਿਸ ਨਾਲ ਨੇਟਿਵ ਐਂਟਰੀ ਵਰਗਾ ਹੀ ਬਿਜ਼ਨਸ ਰੂਟਿੰਗ ਅਤੇ ਮਲਟੀ-ਨੋਡ ਫੇਲਓਵਰ ਹਾਸਲ ਹੁੰਦਾ ਹੈ।

ਫਰੰਟਐਂਡ ਸੰਯੁਕਤ ਡੀਬੱਗਿੰਗ ਲਈ (ਜਿਵੇਂ `Captcha.hix`), `~/rs/any/webc` ਵਿੱਚ `bun dev` ਚਲਾਓ ਅਤੇ ਡਿਫਾਲਟ ਤੌਰ 'ਤੇ ਪੋਰਟ `18762` 'ਤੇ ਸੁਣ ਰਹੇ `bun demo/cf/dev.js` ਨਾਲ ਵਰਤੋਂ ਕਰੋ।

## ਆਰਕੀਟੈਕਚਰ ਅਤੇ ਮੁੜ-ਉਪਯੋਗ

- ਕਰਾਸ-ਟਾਰਗੇਟ ਪ੍ਰੋਬ ਐਡੈਪਟੇਸ਼ਨ ਲਾਇਬ੍ਰੇਰੀ [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): `PG_URL` ਤੇ `VK_URL` ਦੇ ਪਾਰਸਿੰਗ ਅਤੇ ਬਹੁ-ਨੋਡ ਜਾਂਚ ਲੌਜਿਕ ਨੂੰ ਡੈੱਲੀਟ ਕਰਕੇ ਪੇਸ਼ ਕਰਦੀ ਹੈ, ਜਿਸਨੂੰ ਇਹ ਉਦਾਹਰਨ ਤੇ [demo/native](https://github.com/anydb-run/api/tree/main/demo/native) ਦੋਵੇਂ ਸਾਂਝੇ ਤੌਰ 'ਤੇ ਕਾਲ ਕਰ ਸਕਦੇ ਹਨ
- ਐਂਟਰੀ ਗਲੂ ਕੋਡ [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): ਮੋਡੀਊਲ ਇਨੀਸ਼ੀਅਲਾਈਜ਼ੇਸ਼ਨ ਵੇਲੇ `@cf_sock.init_cf_sockets()`, `@demo_db.register()` ਤੇ ਰੂਟਿੰਗ ਫੈਕਟਰੀ ਨੂੰ ਰਜਿਸਟਰ ਕਰਦਾ ਹੈ, ਤੇ ਹੋਸਟ ਲਈ `cf_on` ਤੇ `http_start` ਐਕਸਪੋਰਟ ਕਰਦਾ ਹੈ
- ਸਾਕੇਟ ਬ੍ਰਿਜ ਐਂਟਰੀ [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): ਸ਼ੁੱਧ HTTP ਬ੍ਰਿਜ ਉੱਤੇ `cloudflare:sockets` ਲਗਾਉਂਦਾ ਹੈ, ਅਤੇ [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) ਰਿਕਵੇਸਟਾਂ ਨੂੰ ਸਿੱਧਾ ਬ੍ਰਿਜ ਲੇਅਰ ਵੱਲ ਫਾਰਵਰਡ ਕਰਦਾ ਹੈ
- ਸਾਂਝੀਆਂ ਸਕ੍ਰਿਪਟਾਂ ਤੇ ਟੈਸਟ ਸਹਾਇਤਾ: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) ਬਾਈਨਰੀ ਫ੍ਰੇਮਾਂ ਦੇ ਐਨਕੋਡਿੰਗ/ਡੀਕੋਡਿੰਗ ਤੇ ਫੰਕਸ਼ਨ ਆਈਡੈਂਟੀਫਾਇਰ ਪਾਰਸਿੰਗ ਲਈ ਜ਼ਿੰਮੇਵਾਰ ਹੈ, [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) `workerd` ਰਨ ਡਾਇਰੈਕਟਰੀ ਤਿਆਰ ਕਰਦਾ ਹੈ, [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) ਸਥਾਨਕ ਸਿਮੂਲੇਟਿਡ ਸੇਵਾਵਾਂ ਪ੍ਰਦਾਨ ਕਰਦਾ ਹੈ

## ਪ੍ਰਦਰਸ਼ਨ ਤੇ ਆਕਾਰ ਅਨੁਕੂਲਨ

- ਇੰਲਾਈਨ SIMD128 ਨਿਰਦੇਸ਼: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) `wasm` ਤੇ `wasm-gc` ਟਾਰਗੇਟਾਂ ਲਈ [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) ਨੂੰ ਚਾਲੂ ਕਰਦਾ ਹੈ ਤੇ `@simd` ਵੈਕਟਰ ਨਿਰਦੇਸ਼ਾਂ ਰਾਹੀਂ ਬਫਰ ਬਾਈਟ ਖੋਜ ਨੂੰ ਤੇਜ਼ ਕਰਦਾ ਹੈ
- ਇਕੀਕ੍ਰਿਤ ਅਨੁਕੂਲਨ ਪ੍ਰੀਸੈੱਟ: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) ਤੇ [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) Cloudflare Workers ਦੁਆਰਾ ਸਮਰਥਿਤ ਫੀਚਰ ਸੈੱਟ ਨੂੰ ਬਣਾਈ ਰੱਖਦੇ ਹਨ, ਤੇ [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) ਤੇ [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js) ਇਨ੍ਹਾਂ ਨੂੰ ਡਿਫਾਲਟ ਤੌਰ 'ਤੇ ਚਾਲੂ ਕਰਦੇ ਹਨ
- ਰਿਲੀਜ਼ ਕਟਾਈ ਤੇ ਡੀਬੱਗਿੰਗ ਵਿਚਕਾਰ ਸੰਤੁਲਨ: Release ਬਿਲਡ `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` ਤੇ `--strip-*` ਚਾਲੂ ਕਰਕੇ ਡੀਬੱਗਿੰਗ ਸੈਕਸ਼ਨਾਂ ਨੂੰ ਹਟਾਉਂਦਾ ਹੈ; Debug ਬਿਲਡ `-O1 -g` ਦੀ ਵਰਤੋਂ ਕਰਕੇ ਡੀਬੱਗਿੰਗ ਸਿੰਬਲ ਬਰਕਰਾਰ ਰੱਖਦਾ ਹੈ, ਤੇ ਸਕ੍ਰਿਪਟ `--opt` ਰਾਹੀਂ ਅਨੁਕੂਲਨ ਪੱਧਰ ਨੂੰ ਓਵਰਰਾਈਡ ਕਰਨ ਦੀ ਸਹੂਲਤ ਦਿੰਦੀ ਹੈ
- ਲਿੰਕ-ਸਮੇਂ ਸਟ੍ਰਿੰਗ ਅਨੁਕੂਲਨ: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) `use-js-builtin-string` ਤੇ `imported-string-constants` ਚਾਲੂ ਕਰਦਾ ਹੈ ਤੇ `wasm_esm_integration_builtins` ਨਾਲ ਮਿਲ ਕੇ ਸਟ੍ਰਿੰਗ ਬ੍ਰਿਜ ਦਾ ਆਕਾਰ ਘਟਾਉਂਦਾ ਹੈ

## ਕਨਫਿਗਰੇਸ਼ਨ ਵਿਵਰਣ

- ਟਾਰਗੇਟ Worker ਨਾਮ: ਸਥਾਨਕ `demo/cf/conf/cf/CF.js` ਵਿੱਚ `CF_NAME` ਐਕਸਪੋਰਟ ਕਰੋ, ਜਾਂ ਵਾਤਾਵਰਣ ਚਰ `CF_WORKER_NAME` ਰਾਹੀਂ ਇਸਨੂੰ ਓਵਰਰਾਈਡ ਕਰੋ; ਕਨਫਿਗਰ ਨਾ ਹੋਣ 'ਤੇ [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js) 'ਤੇ ਵਾਪਸ ਚਲਾ ਜਾਂਦਾ ਹੈ
- ਇੰਟਰਫੇਸ ਕ੍ਰੈਡੈਂਸ਼ਲ: `~/.config/token/cf.js` ਵਿੱਚ `CF_TOKEN` ਤੇ `CF_ID` ਐਕਸਪੋਰਟ ਕਰੋ
- ਡਾਟਾਬੇਸ ਅਤੇ ਕੈਸ਼ ਖੋਜ: `demo/cf/conf/cf/env.js` ਜਾਂ ਵਾਤਾਵਰਣ ਚਰਾਂ ਵਿੱਚ `PG_URL`, `VK_URL` ਸੈੱਟ ਕਰੋ, ਕਈ ਸਮ-ਪੱਧਰੀ ਨੋਡਾਂ ਨੂੰ ਅੰਗਰੇਜ਼ੀ ਕੋਮਾ ਨਾਲ ਵੱਖ ਕਰੋ, [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) ਇਨ੍ਹਾਂ ਨੂੰ `secret_text` ਵਜੋਂ ਪਛਾਣ ਕੇ ਅੱਪਲੋਡ-ਬਾਈਂਡ ਕਰੇਗਾ

```sh
# ਕਈ ਨੋਡਾਂ ਦਾ ਕਨੈਕਸ਼ਨ ਸਟ੍ਰਿੰਗ ਉਦਾਹਰਨ
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## ਚਲਾਉਣਾ ਅਤੇ ਡਿਪਲੋਇਮੈਂਟ

```sh
# demo/native ਤੇ demo/cf ਦੇ ਐਂਡ-ਟੂ-ਐਂਡ ਟੈਸਟ ਚਲਾਓ (SIMD128, RPC, ਕੈਪਚਾ ਤੇ ਫੇਲਓਵਰ ਦੀ ਜਾਂਚ ਕਰੋ)
bun test ./demo/test.js

# ਸਥਾਨਕ workerd ਡਿਵੈਲਪਮੈਂਟ ਸਰਵਿਸ ਸ਼ੁਰੂ ਕਰੋ (ਡਿਫਾਲਟ ਤੌਰ 'ਤੇ http://127.0.0.1:18762 'ਤੇ ਸੁਣਦੀ ਹੈ)
bun demo/cf/dev.js

# Debug ਅਤੇ Release ਆਪਟੀਮਾਈਜ਼ੇਸ਼ਨ ਪੱਧਰਾਂ ਉੱਤੇ ਵੱਖ-ਵੱਖ ਬਿਲਡ ਟਿਊਣਾ
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# ਪੈਕੇਜਿੰਗ ਅਤੇ ਆਪਟੀਮਾਈਜ਼ੇਸ਼ਨ ਕਰੋ, Cloudflare Workers 'ਤੇ ਅੱਪਲੋਡ-ਡਿਪਲੋਇ ਕਰੋ ਅਤੇ ਆਨਲਾਈਨ ਜਾਂਚ ਚਲਾਓ
bun demo/cf/dist.js
```
