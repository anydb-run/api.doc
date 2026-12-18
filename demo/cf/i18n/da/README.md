# demo/cf

Backend-eksempel, der kører binære RPC- og captcha-grænseflader på Cloudflare Workers Wasm-GC baseret på [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), og opdager PostgreSQL- og Valkey-noder via `cloudflare:sockets` (uden hosting af statiske filer).

Dynamiske anmodninger føres gennem en ikke-JSPI-callbackbro ind i MoonBit-coroutines, hvilket giver samme forretningsroutning og failover mellem flere noder som den native indgang.

Til frontend-samarbejdsafprøvning (f.eks. `Captcha.hix`) skal du køre `bun dev` i `~/rs/any/webc` og bruge den sammen med `bun demo/cf/dev.js`, som standard lytter på port `18762`.

## Arkitektur og genbrug

- Portabelt bibliotek til sondering af forskellige mål [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): Indkapsler fortolkning af `PG_URL` og `VK_URL` samt logikken til sondring af flere noder, så det kan bruges af både dette eksempel og [demo/native](https://github.com/anydb-run/api/tree/main/demo/native)
- Indgangsklæbemiddel [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): Registrerer `@cf_sock.init_cf_sockets()`, `@demo_db.register()` og routingfabrikken under modulinitialisering og eksporterer `cf_on` og `http_start` til værten
- Socket-broindgang [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): Monter `cloudflare:sockets` oven på en ren HTTP-bro, og lad [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) videresende anmodninger direkte til brolaget
- Fælles skript og testhjælp: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) håndterer kodning og afkodning af binære rammer samt fortolkning af funktionsidentifikatorer, [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) sammensætter `workerd`-kørekataloget, og [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) leverer en lokal simuleret tjeneste

## Ydeevne- og størrelsesoptimering

- Inline SIMD128-instruktioner: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) aktiverer [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) for måltypen `wasm` og `wasm-gc` og bruger vektorinstruktioner med `@simd` til at fremskynde hentning af bytes i buffere
- Samlet optimeringsprofil: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) og [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) vedligeholder den samling af funktioner, som Cloudflare Workers understøtter, og som aktiveres som standard af [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) og [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js)
- Afvejning mellem produktionstrimning og fejlfinding: Produktionsbyggerier aktiverer `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` og `--strip-*` for at fjerne fejlfindingsdata; fejlfindingsbyggerier bruger `-O1 -g` for at bevare fejlfindingssymboler, og skriptet understøtter at overskrive optimeringsniveauet med `--opt`
- Stringoptimering under linking: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) aktiverer `use-js-builtin-string` og `imported-string-constants` og reducerer sammen med `wasm_esm_integration_builtins` størrelsen på stringbroer

## Konfigurationsvejledning

- Mål-Worker-navn: Eksporter `CF_NAME` fra den lokale fil `demo/cf/conf/cf/CF.js`, eller overskriv den med miljøvariablen `CF_WORKER_NAME`. Hvis den ikke er konfigureret, falder systemet tilbage på [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js)
- Grænsefladelegitimationsoplysninger: Eksporter `CF_TOKEN` og `CF_ID` fra `~/.config/token/cf.js`
- Database- og cacheopdagelse: Angiv `PG_URL` og `VK_URL` i `demo/cf/conf/cf/env.js` eller som miljøvariabler. Flere ligeværdige noder adskilles med engelske kommaer. [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) genkender dem som `secret_text` og uploader dem som bindingsdata.

```sh
# Eksempel på forbindelsesstrenge til flere noder
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## Kørsel og implementering

```sh
# Kør end-to-end-test, der dækker demo/native og demo/cf (validerer SIMD128, RPC, captcha og failover)
bun test ./demo/test.js

# Start den lokale workerd-udviklingstjeneste (lytter standard til http://127.0.0.1:18762)
bun demo/cf/dev.js

# Kompilér outputtet med henholdsvis Debug- og Release-optimeringsniveau
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# Pak og optimer, upload og implementér til Cloudflare Workers, og kør validering i produktion
bun demo/cf/dist.js
```
