# demo/cf

Ett bakändeexempel baserat på [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) som kör binära RPC- och captcha-gränssnitt i Cloudflare Workers Wasm-GC samt upptäcker PostgreSQL- och Valkey-noder via `cloudflare:sockets` (utan statiska filer).

Dynamiska anrop leds via en icke-JSPI-kallbacksbro in i MoonBit-kooperativer, vilket ger affärsroutning och failover över flera noder i enlighet med den nativa ingångspunkten.

För integrationstest med frontend (t.ex. `Captcha.hix`), kör `bun dev` i `~/rs/any/webc` och kombinera med `bun demo/cf/dev.js` som som standard lyssnar på port `18762`.

## Arkitektur och återanvändning

- Anpassningsbibliotek för måloberoende sondning [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): kapslar in tolkning av `PG_URL` och `VK_URL` samt logik för sondning av flera noder, och används gemensamt av detta exempel och [demo/native](https://github.com/anydb-run/api/tree/main/demo/native)
- Ingångsklibb [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): registrerar `@cf_sock.init_cf_sockets()`, `@demo_db.register()` samt ruttfabriken vid modulinitialisering, och exporterar `cf_on` och `http_start` till värden
- Socketsbro-ingångspunkt [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): monterar `cloudflare:sockets` på en ren HTTP-bro, och [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) vidarebefordrar anrop direkt till bro-lagret
- Gemensamma skript och testhjälpmedel: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) hanterar kodning och avkodning av binära ramar samt tolkning av funktionsidentifierare, [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) sätter samman `workerd`-körningskatalogen, och [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) tillhandahåller en lokal simulerad tjänst

## Prestanda- och storleksoptimering

- Infogade SIMD128-instruktioner: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) aktiverar [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) för målen `wasm` och `wasm-gc` och använder vektorinstruktioner med `@simd` för att accelerera hämtning av bytes i bufferten
- Enhetliga optimeringsförinställningar: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) och [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) underhåller den uppsättning funktioner som stöds av Cloudflare Workers, och aktiveras som standard av [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) respektive [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js)
- Balans mellan publiceringsreducering och felsökning: Release-byggen aktiverar `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` och `--strip-*` för att ta bort felsökningsdata; Debug-byggen använder `-O1 -g` för att bevara felsökningssymboler, och skriptet stöder att skriva över optimeringsnivån med `--opt`
- Strängoptimering under länkning: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) aktiverar `use-js-builtin-string` och `imported-string-constants` och minskar storleken på strängbryggan i kombination med `wasm_esm_integration_builtins`

## Konfigurationsanvisningar

- Mål-Worker-namn: exportera `CF_NAME` i den lokala filen `demo/cf/conf/cf/CF.js`, eller skriv över den med miljövariabeln `CF_WORKER_NAME`. Om ingen konfiguration anges används [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js) som standard
- Gränssnittsbehörigheter: exportera `CF_TOKEN` och `CF_ID` i `~/.config/token/cf.js`
- Databas- och cacheupptäckt: Ställ in `PG_URL` och `VK_URL` i `demo/cf/conf/cf/env.js` eller via miljövariabler. Flera likvärdiga noder separeras med engelska kommatecken. [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) identifierar dem som `secret_text` och laddar upp dem för bindning.

```sh
# Exempel på anslutningssträng för flera noder
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## Körning och driftsättning

```sh
# Kör änd-till-änd-test som täcker demo/native och demo/cf (validerar SIMD128, RPC, captcha och failover)
bun test ./demo/test.js

# Starta lokal workerd-developmentstjänst (lyssnar som standard på http://127.0.0.1:18762)
bun demo/cf/dev.js

# Kompilera produkten med optimeringsnivåerna Debug respektive Release
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# Paketera, optimera, ladda upp och driftsätt till Cloudflare Workers samt kör validering i produktion
bun demo/cf/dist.js
```
