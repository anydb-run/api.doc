# demo/cf

Enghraifft ôl-ddarlun sy'n rhedeg rhyngwyneb RPC deuol a chodau dilysu ar Cloudflare Workers Wasm-GC, yn seiliedig ar [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), ac yn canfod nodau PostgreSQL a Valkey drwy `cloudflare:sockets` (heb gynnal ffeiliau sefydlog).

Mynediadau dynameig yn cael eu trosglwyddo i gorgorotinau MoonBit drwy bont adalbyr heb JSPI, gan wireddu lwybrau busnes cyson â'r mynediad brodorol a throi oddi ar fethiant aml-nod.

Ar gyfer cyd-drochi'r blaen-ddarlun (e.e. `Captcha.hix`), rhedeg `bun dev` yn `~/rs/any/webc` a'i ddefnyddio gyda `bun demo/cf/dev.js` sy'n gwrando ar borth `18762` yn ddiofyn.

## Bensaernïaeth ac ail-ddefnyddio

- Llyfrgell addasu probebion croestarged [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): yn amgáu dadansoddiad `PG_URL` a `VK_URL` a logic canfod lluosog-nod, wedi'i rhannu rhwng yr enghraifft hon a [demo/native](https://github.com/anydb-run/api/tree/main/demo/native)
- Gludiad mynediad [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): wrth gychwyn y modiwl, cofrestrir `@cf_sock.init_cf_sockets()`, `@demo_db.register()` a ffatri fforddio, ac allforir `cf_on` a `http_start` i'r gwesteiwr
- Mynediad pontio soced [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): mae'n ychwanegu `cloudflare:sockets` at y bont HTTP pur, ac mae [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) yn atgyfeirio mynediadau'n uniongyrchol at y haen bontio
- Sgriptiau cyffredin a chymorth profi: mae [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) yn cyfrifol am godio a dadgodio fframiau biniwr a dadansoddi nodweddion ffwythiad, mae [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) yn adeiladu cyfeiriadur rheolaeth `workerd`, a mae [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) yn darparu gwasanaethau efelychu lleol

## Optimeiddio perfformiad a maint

- Gorchmynion SIMD128 mewnlinol: mae [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) yn galluogi [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) ar dargedau `wasm` a `wasm-gc`, gan ddefnyddio gorchmynion fector `@simd` i gyflymu chwiliad byciau mewn byffer
- Rhagosodiadau optimeiddio unedig: mae [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) a [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) yn cadw'r set nodweddion a gefnogir gan Cloudflare Workers, a'u galluogi'n ddiofyn drwy [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) a [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js)
- Cyd-bwysedd rhwng torri rhyddhad a debagio: mae adeiladau Rhyddhad yn galluogi `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` a `--strip-*` i dynnu segmentau debagio; mae adeiladau Debagio yn defnyddio `-O1 -g` i gadw symbolau debagio, ac mae sgriptiau yn cefnogi drosysgrifennu'r lefel optimeiddio gyda `--opt`
- Optimeiddio strynau ar ystod y linkio: mae [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) yn galluogi `use-js-builtin-string` a `imported-string-constants`, ynghyd â `wasm_esm_integration_builtins` i leihau maint pontio strynau

## Nodiadau cyfluniad

- Enw'r Worker targed: allforio `CF_NAME` yn `demo/cf/conf/cf/CF.js` lleol, neu drosysgrifennu trwy newidyn amgylchedd `CF_WORKER_NAME`; os na chaiff ei gyfluniad, dychwelyd i [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js)
- Credydau rhyngwyneb: allforio `CF_TOKEN` a `CF_ID`
- Canfod y gronfa ddata a'r storfa gach: gosodwch `PG_URL` a `VK_URL` yn `demo/cf/conf/cf/env.js` neu mewn newidynnau amgylchedd; ar gyfer noddau cyfartal lluosog, gwahaniaethwch â chomâu Saesneg; bydd [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) yn eu hadnabod fel `secret_text` ar gyfer cysylltu uwchlwythiad

```sh
# Enghraifft o ddolen gysylltu aml-nod
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## Gweithrediad a chyflwyniad

```sh
# Gweithredu profion pen i ben sy'n cwmpasu demo/native a demo/cf (gan wirio SIMD128, RPC, codau dilysu a throi oddi ar fethiant)
bun test ./demo/test.js

# Dechrau gwasanaeth datblygu workerd lleol (yn gwrando ar http://127.0.0.1:18762 yn ddiofyn)
bun demo/cf/dev.js

# Cyfieithu'r cynnyrch ar wahân ar lefel optimeiddio Debug a Release
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# Pacio ac optimeiddio, uwchlwytho a chyflwyno i Cloudflare Workers, a gweithredu gwiriad ar-lein
bun demo/cf/dist.js
```
