# demo/cf

Isang backend na halimbawa na nagpapatakbo ng binary RPC at mga captcha interface sa Cloudflare Workers Wasm-GC gamit ang [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), at nag-a-detect ng mga PostgreSQL at Valkey node gamit ang `cloudflare:sockets` (hindi nagho-host ng static files).

Ang mga dynamic na request ay pumapasok sa mga MoonBit coroutine sa pamamagitan ng isang non-JSPI callback bridge, na nagbibigay ng business routing at multi-node failover na katulad ng native na entry point.

Para sa frontend debugging (hal. `Captcha.hix`), patakbuhin ang `bun dev` sa `~/rs/any/webc` at gamitin kasama ang `bun demo/cf/dev.js` na nagli-listen sa default na port `18762`.

## Arkitektura at muling paggamit

- Cross-target probe adapter library [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): Nag-e-encapsulate ng parsing ng `PG_URL` at `VK_URL` pati na rin ng multi-node detection logic, na maaaring tawagin nang sabay ng halimbawang ito at ng [demo/native](https://github.com/anydb-run/api/tree/main/demo/native)
- Entry-point glue [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): Sa pag-initialize ng module, nirerehistro nito ang `@cf_sock.init_cf_sockets()`, `@demo_db.register()`, at ang routing factory, at inilalabas nito sa host ang `cf_on` at `http_start`
- Socket bridge entry point [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): i-mount ang `cloudflare:sockets` sa ibabaw ng isang purong HTTP bridge; direktang ipinapasa ng [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) ang mga request sa bridge layer
- Mga common script at test helper: Ang [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) ang responsable sa binary frame encoding/decoding at function identifier parsing; ang [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) ang nag-a-assemble ng `workerd` runtime directory; at ang [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) ay nagbibigay ng lokal na mock service

## Pag-optimize ng performance at laki

- Inline SIMD128 instruction: Sa [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg), pinapagana ang [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) para sa `wasm` at `wasm-gc` na target, at ginagamit ang mga `@simd` vector instruction upang pabilisan ang buffer byte retrieval
- Pinag-isang optimization preset: Ang [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) at [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) ay nagpapanatili ng set ng mga feature na suportado ng Cloudflare Workers, at default na pinapagana ng [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) at [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js)
- Balanse sa pagitan ng release trimming at debugging: Sa Release build, pinapagana ang `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz`, at `--strip-*` upang tanggalin ang mga debug section; sa Debug build, ginagamit ang `-O1 -g` upang mapanatili ang mga debug symbol, at sinusuportahan ng script ang pag-overwrite sa optimization level gamit ang `--opt`
- Link-time string optimization: Sa [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg), pinapagana ang `use-js-builtin-string` at `imported-string-constants`, kasama ang `wasm_esm_integration_builtins` upang bawasan ang laki ng string bridge

## Mga paliwanag sa configuration

- Pangalan ng target Worker: I-export ang `CF_NAME` sa lokal na `demo/cf/conf/cf/CF.js`, o i-overwrite ito gamit ang environment variable na `CF_WORKER_NAME`; kung wala nang naka-configure, babalik ito sa [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js)
- Mga kredensyal ng interface: I-export ang `CF_TOKEN` at `CF_ID` sa `~/.config/token/cf.js`
- Pagtuklas sa database at cache: itakda ang `PG_URL` at `VK_URL` sa `demo/cf/conf/cf/env.js` o sa environment variable; ang mga magkakapantay na node ay paghihiwalain gamit ang kuwit, at kinikilala nito ng [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) bilang `secret_text` para sa pag-upload at pag-bind

```sh
# Halimbawa ng connection string para sa maraming node
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## Pagpapatakbo at Pag-deploy

```sh
# Patakbuhin ang end-to-end test na sumasaklaw sa demo/native at demo/cf (i-validate ang SIMD128, RPC, captcha, at failover)
bun test ./demo/test.js

# Simulan ang lokal na workerd development service (default na nagli-listen sa http://127.0.0.1:18762)
bun demo/cf/dev.js

# I-compile ang mga produkto gamit ang bawat antas ng optimisasyon: Debug at Release
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# I-package at i-optimize, i-upload at i-deploy sa Cloudflare Workers, at patakbuhin ang online na pag-verify
bun demo/cf/dist.js
```
