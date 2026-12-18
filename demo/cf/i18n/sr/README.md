# demo/cf

Пример бекенда заснован на [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) који извршава бинарни RPC и интерфејс за верификационе кодове на Cloudflare Workers Wasm-GC, а преко `cloudflare:sockets` открива чворове PostgreSQL-а и Valkey-а (не хостује статичне датотеке).

Динамички захтеви се преко моста за повратне позиве који не користи JSPI уносе у MoonBit корутине, чиме се остварује рутирање послова и пребацавање у случају отказа више чворова на исти начин као код изворног улаза.

За заједничко тестирање френтенда (нпр. `Captcha.hix`) покрените `bun dev` у `~/rs/any/webc` и користите га уз `bun demo/cf/dev.js`, који подразумевано слуша на порту `18762`.

## Arhitektura i ponovna upotreba

- Biblioteka za prilagodljivo sondiranje preko ciljeva [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): enkapsulira parsiranje `PG_URL` i `VK_URL` te logiku detekovanja više čvorova, zajedno koriste ovaj primer i [demo/native](https://github.com/anydb-run/api/tree/main/demo/native)
- Ulazni spojni kod [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): pri inicijalizaciji modula registruje `@cf_sock.init_cf_sockets()`, `@demo_db.register()` i fabriku ruta, a domaćinu izvozi `cf_on` i `http_start`
- Улаз за мост сокет-а [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): на основу моста који користи искључиво HTTP, монтира `cloudflare:sockets`, док [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) директно прослеђује захтеве слоју моста.
- Zajedničke skripte i pomoć za testiranje: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) odgovara za kodiranje/dekodiranje binarnih okvira i parsiranje identifikatora funkcija, [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) sastavlja `workerd` radni direktorijum, a [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) obezbeđuje lokalnu simuliranu uslugu

## Optimizacija performansi i veličine

- Inline SIMD128 instrukcije: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) omogućava [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) za ciljeve `wasm` i `wasm-gc`, koristeći `@simd` vektorske instrukcije za ubrzanje pretrage bajtova u baferu
- Ujednačena optimizaciona podešavanja: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) i [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) održavaju skup karakteristika koje podržava Cloudflare Workers, a podrazumevano ih omogućavaju [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) i [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js)
- Balansiranje rezanja pri objavljivanju i debugovanja: Release kompilacija omogućava `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` i `--strip-*` za uklanjanje debug segmenata; Debug kompilacija koristi `-O1 -g` za zadržavanje debug simbola, a skripta podržava prepisivanje nivoa optimizacije pomoću `--opt`
- Optimizacija niza tokom linkovanja: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) uključuje `use-js-builtin-string` i `imported-string-constants`, uz `wasm_esm_integration_builtins` za smanjenje veličine mosta za nizove

## Objašnjenje konfiguracije

- Ime ciljnog Worker-a: izvozi se kao `CF_NAME` u lokalnoj datoteci `demo/cf/conf/cf/CF.js` ili se prepisuje promenljivom okruženja `CF_WORKER_NAME`; ako nije podešeno, vraća se na [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js)
- Poverenja za interfejs: izvoze se kao `CF_TOKEN` i `CF_ID` u datoteci `~/.config/token/cf.js`
- Otkrivanje baze podataka i keša: u `demo/cf/conf/cf/env.js` ili preko promenljivih okruženja podesite `PG_URL` i `VK_URL`, više ravnopravnih čvorova razdvojite engleskim zarezima, a [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) će ih prepoznati kao `secret_text` i otpremiti za povezivanje

```sh
# Primer niza za povezivanje više čvorova
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## Pokretanje i deploy

```sh
# Покрени крај-до-крај тестове који покривају demo/native и demo/cf (проверавају SIMD128, RPC, верификационе кодове и пребацавање у случају отказа)
bun test ./demo/test.js

# Покрени локални развојни сервис workerd (подразумевано слуша на http://127.0.0.1:18762)
bun demo/cf/dev.js

# Kompilirajte artefakte odvojeno sa optimizacionim nivoima Debug i Release
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# Spakujte i optimizujte, otpremite i deployujte na Cloudflare Workers i pokrenite onlajn proveru
bun demo/cf/dist.js
```
