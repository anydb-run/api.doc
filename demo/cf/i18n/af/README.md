# demo/cf

Agtergrondvoorbeeld wat binêre RPC- en kaptiën-interface op Cloudflare Workers Wasm-GC bedryf, gebaseer op [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), en PostgreSQL- en Valkey-knope met `cloudflare:sockets` opspoor (geen statiese lêers word gehos nie).

Dinamiese versoekies word deur 'n nie-JSPI-koppelroepbrug na MoonBit-koroutines oorgedra, wat sake-roeteering en foutomskakeling oor verskeie knope, identies aan die inheemse invoerpunt, verwesenlik.

Vir voorfront-integrasietoetsing (soos `Captcha.hix`), voer `bun dev` in `~/rs/any/webc` uit en gebruik dit saam met `bun demo/cf/dev.js`, wat standaard poort `18762` beluister.

## Argitektuur en hergebruik

- Doelwit-agnostiese sondeeraanpassingsbiblioteek [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): inkapsuleer die ontleding van `PG_URL` en `VK_URL` sowel as die logika vir die ondersoek van verskeie knope, en word deur hierdie voorbeeld én [demo/native](https://github.com/anydb-run/api/tree/main/demo/native) aangeroep
- Toegangspunt-lym [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): registreer tydens moduluseindialisering `@cf_sock.init_cf_sockets()`, `@demo_db.register()` en die roeteerderfabriek, en voer `cf_on` en `http_start` na die gasheer uit
- Sokkel-brug-invoerpunt [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): `cloudflare:sockets` word bo-op die suiwer HTTP-brug gemonteer, en [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) stuur versoekies direk na die bruggelaag
- Algemene skripte en toetshulpmiddels: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) is verantwoordelik vir die kodeer- en ontkodering van binêre rame en die ontleding van funksie-identifiseerders; [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) stel die `workerd`-uitvoeringsgids saam; [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) verskaf ’n plaaslike gesimuleerde diens

## Prestasie- en grootte-optimalisering

- Binne-in SIMD128-instruksies: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) skakel [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) vir die `wasm`- en `wasm-gc`-teikens in en versnel die ophaal van bufferbytes met behulp van `@simd`-vektorinstruksies
- Saamgestelde optimaliseringsvoorafinstellings: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) en [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) handhaaf die stel funksies wat deur Cloudflare Workers ondersteun word, terwyl [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) en [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js) dit standaard inskakel
- Balans tussen vrystelling-afsnyping en ontleding: Die Release-bou skakel `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` en `--strip-*` in om ontledingsafdelings te verwyder; die Debug-bou gebruik `-O1 -g` om ontledingsimbole te behou, en die skrif ondersteun `--opt` om die optimaliseringsvlak te oorskry
- Stringoptimalisering tydens skakeling: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) skakel `use-js-builtin-string` en `imported-string-constants` in en verminder saam met `wasm_esm_integration_builtins` die grootte van stringbrûe

## Konfigurasieverduideliking

- Teiken-Worker-naam: eksporteer `CF_NAME` in die plaaslike `demo/cf/conf/cf/CF.js`, of oorskry dit met die omgewingsvariabele `CF_WORKER_NAME`; indien dit nie gekonfigureer is nie, val dit terug op [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js)
- Koppelvlak-akkreditasie: eksporteer `CF_TOKEN` en `CF_ID` in `~/.config/token/cf.js`
- DB- en cache-opsporing: Stel `PG_URL` en `VK_URL` in in `demo/cf/conf/cf/env.js` of in omgewingsvariabele; verskeie gelykwaardige nodusse word met Engelse kommas geskei. [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) sal dit as `secret_text` herken en oplaai vir binding

```sh
# Voorbeeld van 'n verbindingsstring vir meervoudige nodusse
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## Uitvoering en ontplooiing

```sh
# Voer end-to-end-toetse uit wat demo/native en demo/cf dek (verifieer SIMD128, RPC, kaptiëns en foutomskakeling)
bun test ./demo/test.js

# Begin die plaaslike workerd-ontwikkelingsdiens (beluister standaard http://127.0.0.1:18762)
bun demo/cf/dev.js

# Kompileer die uitvoerprodukte onderskeidelik met Debug- en Release-optimaliseringsvlakke
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# Pak dit geoptimaliseerd, laai dit op en ontplooi dit op Cloudflare Workers, en voer aanlynverifikasie uit
bun demo/cf/dist.js
```
