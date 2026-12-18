# demo/cf

Nimûneyeke backendê ya li ser [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) avakirî ye, di Cloudflare Workers Wasm-GC de interfaceyên RPC-yê binary û captcha dixebitîne, û bi `cloudflare:sockets` nodeyên PostgreSQL û Valkey vedikole (pelên statîk nabe barê).

Daxwazên dînamîk bi rêya bridgea callbackê ya ne-JSPI dikevin korûtînên MoonBit, rêçkirina karûbarê û failoverê gelek nodeyan bi heman awayî ya xala destpêkê ya native pêk tîne.

Ji bo hevpêvekirina frontendê (wek `Captcha.hix`), di `~/rs/any/webc` de `bun dev` bixebitînin, û bi `bun demo/cf/dev.js` ku bi awayê standard li portê `18762` guhdarî dike re bi kar bînin.

## Mîmarî û dubarahandin

- Pirtûkxaneya guncandinê ya sondajê ya çend armancan [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): analîzkirina `PG_URL` û `VK_URL` û lojîka sondajê ya gelek girêdanan dipêçîne, da ku hem ev nimûne û hem jî [demo/native](https://github.com/anydb-run/api/tree/main/demo/native) bi hev re bi kar bînin
- Glûya xala destpêkê [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): dema destpêkirina modulê, `@cf_sock.init_cf_sockets()`、`@demo_db.register()` û kargeha rêçêkirinê qeyd dike, û `cf_on` û `http_start` ji bo hostê derdixe
- Xala destpêkê ya bridgea soketê [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): li ser bridgea tenê HTTP, `cloudflare:sockets` bar dike; [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) daxwazan rasterast dişîne qata bridgeyê
- Skriptên hevpar û alîkariya ceribandinê: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) ji bo kodkirin û vekodkirina çarçoveyên binary û analîzkirina nîşaneyên fonksiyonan berpirsiyar e, [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) peldanka xebatê ya `workerd` kom dike, [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) xizmeta simulasyonê ya herêmî peyda dike

## Optimîzasyona performansê û mezinahiyê

- Fermanên SIMD128 ên navxweyî: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) di armancên `wasm` û `wasm-gc` de [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) çalak dike, bi fermanên vektorî yên `@simd` lêgerîna bytean a bufferan bileztir dike
- Mîhengên yekbûyî yên optimîzasyonê: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) û [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) komê taybetmendiyan ên ku Cloudflare Workers piştgirî dike diparêzin, û ji aliyê [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) û [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js) ve bi awayê bingehîn tên çalakkirin
- Hevsengiya kêmkirina weşanê û debugkirinê: avakirina Release `--closed-world`、`--type-finalizing`、`--type-merging`、`--optimize-casts`、`--gufa-optimizing`、`-Oz` û `--strip-*` çalak dike da ku beşên debugê rake; avakirina Debug `-O1 -g` bi kar tîne da ku nîşaneyên debugê biparêze, û skript dihêle bi `--opt` asta optimîzasyonê were guhertin
- Optimîzasyona strîngan di dema girêdanê de: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) `use-js-builtin-string` û `imported-string-constants` çalak dike; bi `wasm_esm_integration_builtins` re, mezinahiya pira strîngan kêm dike

## Ravekirina mîhengê

- Navê Workerê yê armancê: di `demo/cf/conf/cf/CF.js` ya herêmî de `CF_NAME` derxin, an bi guherbara hawîrdorê `CF_WORKER_NAME` wê biguherînin; heke nehatibe mîhengkirin, ber bi [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js) ve vedigere
- Daneyên nasnameyê yên navbeynkariyê: di `~/.config/token/cf.js` de `CF_TOKEN` û `CF_ID` derxin
- Lêgerîna bingehdana daneyan û pêşbîrê: Di `demo/cf/conf/cf/env.js` an jî di hawîrdorên guhêrbaran de `PG_URL` û `VK_URL` saz bikin; ji bo gelek girêkên heval, wan bi xalênkoma îngilîzî veqetînin, [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) ew wekî `secret_text` nas dike û bar dike da ku were girêdan

```sh
# Mînaka rêza girêdanê ya pir-girêkî
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## Xebitandin û belavkirin

```sh
# Testên seranserî yên ku demo/native û demo/cf vedibêjin bi dest xwe (SIMD128, RPC, captcha û failover kontrol bikin)
bun test ./demo/test.js

# Xizmeta pêşdebirina workerd a herêmî dest pê bînin (bi awayê standard li http://127.0.0.1:18762 guhdarî dike)
bun demo/cf/dev.js

# Berhemên komilî bi astên optimîzasyonê yên Debug û Release cuda cuda derxin
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# Pakê bikin û optimîze bikin, li ser Cloudflare Workers belav bikin û kontrolkirina serhêl pêk bînin
bun demo/cf/dist.js
```
