# demo/cf

Príklad backendu založený na [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), ktorý v prostredí Cloudflare Workers Wasm-GC prevádzkuje rozhrania binárneho RPC a overovania captcha, a prostredníctvom `cloudflare:sockets` zisťuje dostupnosť uzlov PostgreSQL a Valkey (bez hostovania statických súborov).

Dynamické požiadavky vstupujú do koreutín MoonBit cez mostík s volaniami späť bez JSPI, čím sa dosahuje rovnaké smerovanie prevádzky a prepínanie medzi viacerými uzlami pri zlyhaní ako pri natívnom vstupe.

Pri spoločnom ladení frontendu (napr. `Captcha.hix`) spustite v priečinku `~/rs/any/webc` príkaz `bun dev` a použite ho spolu so skriptom `bun demo/cf/dev.js`, ktorý predvolne počúva na porte `18762`.

## Architektúra a opätovné použitie

- Knižnica prispôsobenia sondu pre rôzne ciele [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): obaľuje analýzu `PG_URL` a `VK_URL` aj logiku zisťovania viacerých uzlov, spoločne ju používajú tento príklad a [demo/native](https://github.com/anydb-run/api/tree/main/demo/native)
- Vstupný spojovací kód [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): pri inicializácii modulu registruje `@cf_sock.init_cf_sockets()`, `@demo_db.register()` a továreň na smerovanie, hostiteľovi exportuje `cf_on` a `http_start`
- Vstupný bod mostíka pre sokety [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): na základe čistého HTTP mostíka pripája `cloudflare:sockets` a [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) priamo preposiela požiadavky do vrstvy mostíka
- Zdieľané skripty a testovacia pomoc: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) zabezpečuje kódovanie a dekódovanie binárnych rámikov a analýzu identifikátorov funkcií, [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) zostavuje priečinok spustenia `workerd`, [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) poskytuje lokálnu simulovanú službu

## Optimalizácia výkonu a veľkosti

- Vložené inštrukcie SIMD128: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) pre ciele `wasm` a `wasm-gc` aktivuje [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm), pomocou vektorových inštrukcií `@simd` zrýchľuje vyhľadávanie bajtov v vyrovnávacej pamäti
- Jednotné prednastavenia optimalizácie: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) a [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) spravujú súbor funkcií podporovaných Cloudflare Workers, predvolene ich aktivujú [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) a [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js)
- Kompromis medzi ostrihaním pri vydávaní a ladením: zostavenie Release aktivuje `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` a `--strip-*` na odstránenie ladiacich sekcií; zostavenie Debug používa `-O1 -g` na zachovanie ladiacich symbolov, skript umožňuje úroveň optimalizácie prepísať pomocou `--opt`
- Optimalizácia reťazcov počas prepojenia: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) zapína `use-js-builtin-string` a `imported-string-constants`, spolu s `wasm_esm_integration_builtins` zmenšuje objem mostíkov pre reťazce

## Vysvetlenie konfigurácie

- Názov cieľového Workera: v lokálnom súbore `demo/cf/conf/cf/CF.js` exportujte `CF_NAME` alebo ho prepíšte prostredníctvom environmentálnej premennej `CF_WORKER_NAME`; ak nie je nastavený, použije sa [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js)
- Prihlasovacie údaje rozhrania: v súbore `~/.config/token/cf.js` exportujte `CF_TOKEN` a `CF_ID`
- Detekcia databázy a vyrovnávacej pamäte: v súbore `demo/cf/conf/cf/env.js` alebo v environmentálnych premenných nastavte `PG_URL` a `VK_URL`, viaceré rovnocenné uzly oddelte anglickou čiarkou; [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) ich rozpozná ako `secret_text` a nahraje na viazanie

```sh
# Príklad reťazca na pripojenie viacerých uzlov
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## Prevádzka a nasadenie

```sh
# Spustí end-to-end testy pre priečinky demo/native a demo/cf (overenie SIMD128, RPC, captcha a prepínania pri zlyhaní)
bun test ./demo/test.js

# Spustí lokálny vývojový server workerd (predvolne počúva na http://127.0.0.1:18762)
bun demo/cf/dev.js

# Kompilujte výstupy s úrovňami optimalizácie Debug a Release
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# Zabaľte s optimalizáciou, nahrajte a nasadte do Cloudflare Workers a spustite online overenie
bun demo/cf/dist.js
```
