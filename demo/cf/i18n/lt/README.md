# demo/cf

Ant [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) pagrįstas back-end pavyzdys: Cloudflare Workers Wasm-GC aplinkoje vykdomos binarinės RPC ir CAPTCHA sąsajos, o per `cloudflare:sockets` aptinkami PostgreSQL ir Valkey mazgai (statinių failų neteikia).

Dinaminiai užklausimai per ne-JSPI grįžtamojo skambučio tiltą perduodami į MoonBit korutinas, pasiekiant tą patį verslo maršrutizavimą ir kelių mazgų gedimo perjungimą kaip natyviniame įėjimo taške.

Priekinės dalies derinimui (pvz., `Captcha.hix`) kataloge `~/rs/any/webc` paleiskite `bun dev` kartu su `bun demo/cf/dev.js`, kuris pagal numatymą klausosi `18762` uosto.

## Architektūra ir pakartotinis naudojimas

- Tikslo platformoms pritaikoma zondavimo biblioteka [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): apgaubia `PG_URL` ir `VK_URL` analizavimo bei kelių mazgų aptikimo logiką, kurią bendrai naudoja šis pavyzdys ir [demo/native](https://github.com/anydb-run/api/tree/main/demo/native)
- Įėjimo jungiamoji logika [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): modulio inicijavimo metu registruoja `@cf_sock.init_cf_sockets()`, `@demo_db.register()` ir maršrutizavimo gamyklą, taip pat eksportuoja į priimančiąją aplinką `cf_on` ir `http_start`
- Lizdo tilto įėjimo taškas [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): ant grynai HTTP tilto prijungiamas `cloudflare:sockets`, o [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) tiesiogiai persiunčia užklausas į tilto sluoksnį
- Bendri skriptai ir testavimo pagalbinės priemonės: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) atsako už dvejetainių kadrų kodavimą ir dekodavimą bei funkcijų identifikatorių analizę, [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) suformuoja `workerd` paleidimo katalogą, o [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) teikia vietines imitacines paslaugas

## Našumo ir dydžio optimizavimas

- Įterptinės SIMD128 instrukcijos: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) tikslams `wasm` ir `wasm-gc` įjungia [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) ir, pasitelkdamas `@simd` vektorines instrukcijas, spartina baitų paiešką buferiuose
- Vieningos optimizavimo išankstinės nuostatos: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) ir [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) prižiūri Cloudflare Workers palaikomų funkcijų rinkinį, kurį pagal nutylėjimą įjungia [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) ir [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js)
- Leidimo supaprastinimas ir derinimo pusiausvyra: Release kompiliavimas įjungia `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` ir `--strip-*`, kad būtų pašalinti derinimo skyriai; Debug kompiliavimas naudoja `-O1 -g` ir išsaugo derinimo simbolius, o skriptai leidžia optimizavimo lygį pakeisti su `--opt`
- Nuorodų etapo eilučių optimizavimas: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) įjungia `use-js-builtin-string` ir `imported-string-constants`, o kartu su `wasm_esm_integration_builtins` sumažina eilučių tilto dydį

## Konfigūravimo paaiškinimai

- Tikslinio Workerio pavadinimas: vietiniame faile `demo/cf/conf/cf/CF.js` eksportuokite `CF_NAME` arba pakeiskite jį aplinkos kintamuoju `CF_WORKER_NAME`; jei konfigūracija nenurodyta, bus naudojamas [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js)
- Sąsajos prisijungimo duomenys: faile `~/.config/token/cf.js` eksportuokite `CF_TOKEN` ir `CF_ID`
- Duomenų bazės ir talpyklos aptikimas: nustatykite `PG_URL` ir `VK_URL` faile `demo/cf/conf/cf/env.js` arba aplinkos kintamajame; kelis lygiaverčius mazgus atskirkite anglų k. kableliais – [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) juos atpažins kaip `secret_text` ir įkels bei prisiškins.

```sh
# Daugelio mazgų jungties pavyzdys
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## Paleidimas ir diegimas

```sh
# Paleisti galinių galų testus, apimančius demo/native ir demo/cf (tikrinami SIMD128, RPC, CAPTCHA ir gedimo perjungimas)
bun test ./demo/test.js

# Paleisti vietinę workerd plėtros paslaugą (pagal numatymą klausosi http://127.0.0.1:18762)
bun demo/cf/dev.js

# Atskirai sukompiliuokite rezultatus su Debug ir Release optimizavimo lygiais
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# Supakuokite, optimizuokite, įkelkite į Cloudflare Workers ir paleiskite internetinę patikrą
bun demo/cf/dist.js
```
