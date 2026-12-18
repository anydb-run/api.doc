# demo/cf

[hix/core](https://github.com/anydb-run/api/tree/main/hix/core) ಆಧಾರಿತ Cloudflare Workers Wasm-GC ನಲ್ಲಿ ಬೈನರಿ RPC ಮತ್ತು ಕ್ಯಾಪ್ಚಾ ಇಂಟರ್ಫೇಸ್‌ಗಳನ್ನು ಚಾಲನೆ ಮಾಡುವ ಬ್ಯಾಕ್‌ಎಂಡ್ ಉದಾಹರಣೆ; `cloudflare:sockets` ಮೂಲಕ PostgreSQL ಮತ್ತು Valkey ನೋಡ್‌ಗಳನ್ನು ಪತ್ತೆಹಚ್ಚುತ್ತದೆ (ಸ್ಟ್ಯಾಟಿಕ್ ಫೈಲ್‌ಗಳನ್ನು ಹೋಸ್ಟ್ ಮಾಡುವುದಿಲ್ಲ).

ಡೈನಾಮಿಕ್ ವಿನಂತಿಗಳು JSPI-ವೇಗ ಕಾಲ್ಬ್ಯಾಕ್ ಬ್ರಿಜ್ ಮೂಲಕ MoonBit ಕೋರೋಟಿನ್‌ಗಳಿಗೆ ಪ್ರವೇಶಿಸುತ್ತವೆ; ಇದರಿಂದ ನೇಟಿವ್ ಎಂಟ್ರಿ ಪಾಯಿಂಟ್‌ಗೆ ಸಮಾನ ವ್ಯಾಪಾರಿಕ ರೌಟಿಂಗ್ ಮತ್ತು ಮಲ್ಟಿ-ನೋಡ್ ಫಾಲ್‌ಓವರ್ ಸಾಧ್ಯವಾಗುತ್ತದೆ.

ಫ್ರಂಟ್‌ಎಂಡ್ ಸಂಯೋಜಿತ ಪರೀಕ್ಷೆ (ಉದಾ. `Captcha.hix`) ಗೆ, `~/rs/any/webc` ನಲ್ಲಿ `bun dev` ಕಳೆಯಿರಿ ಮತ್ತು ಮೂಲಭೂತವಾಗಿ `18762` ಪೋರ್ಟ್‌ನಲ್ಲಿ ಕಚ್ಚುವ `bun demo/cf/dev.js` ಜೊತೆಗೆ ಬಳಸಿ.

## ವಾಸ್ತುಶಿಲ್ಪ ಮತ್ತು ಮರುಬಳಕೆ

- ಲಕ್ಷ್ಯಗಳ ನಡುವಿನ ಪ್ರೋಬ್ ಅಡಾಪ್ಟೇಶನ್ ಲೈಬ್ರರಿ [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): `PG_URL` ಮತ್ತು `VK_URL` ವಿಶ್ಲೇಷಣೆ ಹಾಗೂ ಬಹು-ನೋಡ್ ಪತ್ತೆ ತರ್ಕವನ್ನು ಸಂಕೋಚಿಸಿ, ಈ ಮಾದರಿ ಮತ್ತು [demo/native](https://github.com/anydb-run/api/tree/main/demo/native) ಎರಡರಿಂದಲೂ ಕರೆಯಲು ಒದಗಿಸುತ್ತದೆ
- ಎಂಟ್ರಿ‌ಪಾಯಿಂಟ್ ಗ್ಲೂ ಕೋಡ್ [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): ಮಾಡ್ಯೂಲ್ ಆರಂಭಿಸುವಾಗ `@cf_sock.init_cf_sockets()`, `@demo_db.register()` ಮತ್ತು ರೂಟಿಂಗ್ ಫ್ಯಾಕ್ಟರಿಯನ್ನು ನೋಂದಾಯಿಸಿ, ಹೋಸ್ಟ್‌ಗೆ `cf_on` ಮತ್ತು `http_start` ಅನ್ನು ರಫ್ತು ಮಾಡುತ್ತದೆ
- ಸಾಕೆಟ್ ಬ್ರಿಜ್ ಎಂಟ್ರಿ [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): ಶುದ್ಧ HTTP ಬ್ರಿಜ್ ಮುಲಾಸಾರದ ಮೇಲೆ `cloudflare:sockets` ಅನ್ನು ಅಳವಡಿಸಲಾಗಿದೆ; [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) ವಿನಂತಿಗಳನ್ನು ನೇರವಾಗಿ ಬ್ರಿಜ್ ಸ್ತರಕ್ಕೆ ಮುಂದುಗೂಸುತ್ತದೆ
- ಸಾಮಾನ್ಯ ಸ್ಕ್ರಿಪ್ಟ್‌ಗಳು ಮತ್ತು ಪರೀಕ್ಷಾ ಸಹಾಯಕಗಳು: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) ಬೈನರಿ ಫ್ರೇಮ್ ಎನ್‌ಕೋಡಿಂಗ್/ಡಿಕೋಡಿಂಗ್ ಮತ್ತು ಫಂಕ್ಷನ್ ಗುರುತು ವಿಶ್ಲೇಷಣೆಯನ್ನು ನಿರ್ವಹಿಸುತ್ತದೆ, [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) `workerd` ರನ್‌ಟೈಮ್ ಡೈರೆಕ್ಟರಿಯನ್ನು ಜೋಡಿಸುತ್ತದೆ, [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) ಸ್ಥಳೀಯ ಅನುಕರಣ ಸೇವೆಯನ್ನು ಒದಗಿಸುತ್ತದೆ

## ಕಾರ್ಯಕ್ಷಮತೆ ಮತ್ತು ಗಾತ್ರದ ಅನುಕೂಲಕರೀಕರಣ

- ಅಂತರ್ನಿಹಿತ SIMD128 ಸೂಚನೆಗಳು: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) `wasm` ಮತ್ತು `wasm-gc` ಲಕ್ಷ್ಯಗಳಲ್ಲಿ [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) ಅನ್ನು ಸಕ್ರಿಯಗೊಳಿಸಿ, `@simd` ವೆಕ್ಟರ್ ಸೂಚನೆಗಳ ಮೂಲಕ ಬಫರ್ ಬೈಟ್ ಹುಡುಕಾಟವನ್ನು ವೇಗಗೊಳಿಸುತ್ತದೆ
- ಏಕೀಕೃತ ಅನುಕೂಲಕರೀಕರಣ ಪೂರ್ವನಿರ್ಧಾರಗಳು: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) ಮತ್ತು [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) Cloudflare Workers ಬೆಂಬಲಿಸುವ ವೈಶಿಷ್ಟ್ಯಗಳ ಸಮೂಹವನ್ನು ನಿರ್ವಹಿಸುತ್ತವೆ; [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) ಮತ್ತು [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js) ಅವುಗಳನ್ನು ಡೀಫಾಲ್ಟ್ ಆಗಿ ಸಕ್ರಿಯಗೊಳಿಸುತ್ತವೆ
- ರಿಲೀಸ್ ಕಟ್‌ಡೌನ್ ಮತ್ತು ಡೀಬಗ್ಗಿಂಗ್‌ನ ಸಮತೋಲನ: Release ನಿರ್ಮಾಣವು `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` ಮತ್ತು `--strip-*` ಅನ್ನು ಸಕ್ರಿಯಗೊಳಿಸಿ ಡೀಬಗ್ ವಿಭಾಗಗಳನ್ನು ತೆಗೆದುಹಾಕುತ್ತದೆ; Debug ನಿರ್ಮಾಣವು `-O1 -g` ಬಳಸಿ ಡೀಬಗ್ ಸಂಕೇತಗಳನ್ನು ಉಳಿಸುತ್ತದೆ, ಹಾಗೂ ಸ್ಕ್ರಿಪ್ಟ್ `--opt` ಮೂಲಕ ಅನುಕೂಲಕರೀಕರಣ ಮಟ್ಟವನ್ನು ಮರುಬರೆಯಲು ಬೆಂಬಲಿಸುತ್ತದೆ
- ಲಿಂಕ್ ಸಮಯದ ಸ್ಟ್ರಿಂಗ್ ಅನುಕೂಲಕರೀಕರಣ: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) `use-js-builtin-string` ಮತ್ತು `imported-string-constants` ಅನ್ನು ಸಕ್ರಿಯಗೊಳಿಸಿ, `wasm_esm_integration_builtins` ಜೊತೆಗೆ ಸ್ಟ್ರಿಂಗ್ ಬ್ರಿಡ್ಜ್ ಗಾತ್ರವನ್ನು ಕಡಿಮೆ ಮಾಡುತ್ತದೆ

## ಕಾನ್ಫಿಗರೇಶನ್ ವಿವರಣೆ

- ಲಕ್ಷ್ಯ Worker ಹೆಸರು: ಸ್ಥಳೀಯ `demo/cf/conf/cf/CF.js` ನಲ್ಲಿ `CF_NAME` ಅನ್ನು ರಫ್ತು ಮಾಡಿ ಅಥವಾ ಪರಿಸರ ಚರ `CF_WORKER_NAME` ಮೂಲಕ ಮರುಬರೆಯಿರಿ; ಕಾನ್ಫಿಗರ್ ಮಾಡದಿದ್ದರೆ [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js) ಗೆ ಹಿಮ್ಮೆಟ್ಟುತ್ತದೆ
- ಇಂಟರ್ಫೇಸ್ ಪ್ರಮಾಣೀಕರಣ ದಾಖಲೆಗಳು: `~/.config/token/cf.js` ನಲ್ಲಿ `CF_TOKEN` ಮತ್ತು `CF_ID` ಅನ್ನು ರಫ್ತು ಮಾಡಿ
- ಡೇಟಾಬೇಸ್ ಮತ್ತು ಕ್ಯಾಶ್ ಪತ್ತೆ: `demo/cf/conf/cf/env.js` ನಲ್ಲಿ ಅಥವಾ ಪರಿಸರ ಚರಗಳಲ್ಲಿ `PG_URL`, `VK_URL` ಅನ್ನು ಸೆಟ್ ಮಾಡಿ; ಹಲವು ಸಮಾನ ನೋಡ್‌ಗಳನ್ನು ಇಂಗ್ಲಿಷ್ ಕಾಮಾಗಳಿಂದ ವಿಭಜಿಸಿ, [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) ಅವುಗಳನ್ನು `secret_text` ಆಗಿ ಗುರುತಿಸಿ ಅಪ್‌ಲೋಡ್ ಮಾಡಿ ಬೈಂಡ್ ಮಾಡುತ್ತದೆ

```sh
# ಹಲವು ನೋಡ್‌ಗಳ ಸಂಪರ್ಕ ಸ್ಟ್ರಿಂಗ್ ಉದಾಹರಣೆ
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## ಚಾಲನೆ ಮತ್ತು ಡಿಪ್ಲಾಯ್‌ಮೆಂಟ್

```sh
# demo/native ಮತ್ತು demo/cf ಅನ್ನು ಒಳಗೊಂಡ ಎಂಡ್-ಟು-ಎಂಡ್ ಪರೀಕ್ಷೆಗಳನ್ನು ಚಾಲನೆ ಮಾಡುತ್ತದೆ (SIMD128, RPC, ಕ್ಯಾಪ್ಚಾ ಮತ್ತು ಫಾಲ್‌ಓವರ್ ಪರಿಶೀಲನೆ)
bun test ./demo/test.js

# ಸ್ಥಳೀಯ workerd ಡೆವೆಲಪ್‌ಮೆಂಟ್ ಸೇವೆಯನ್ನು ಆರಂಭಿಸುತ್ತದೆ (ಮೂಲಭೂತವಾಗಿ http://127.0.0.1:18762 ಮೇಲೆ ಕಚ್ಚುತ್ತದೆ)
bun demo/cf/dev.js

# Debug ಮತ್ತು Release ಆಪ್ಟಿಮೈಸೇಶನ್ ಮಟ್ಟಗಳಲ್ಲಿ ಉತ್ಪನ್ನಗಳನ್ನು ಪ್ರತ್ಯೇಕವಾಗಿ ಕಂಪೈಲ್ ಮಾಡಿ
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# ಪ್ಯಾಕೇಜ್ ಮಾಡಿ ಆಪ್ಟಿಮೈಸ್ ಮಾಡಿ, Cloudflare Workers ಗೆ ಅಪ್‌ಲೋಡ್ ಮಾಡಿ ಡಿಪ್ಲಾಯ್ ಮಾಡಿ ಮತ್ತು ಆನ್‌ಲೈನ್ ಪರಿಶೀಲನೆಯನ್ನು ನಿರ್ವಹಿಸಿ
bun demo/cf/dist.js
```
