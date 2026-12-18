# demo/cf

Een back-endvoorbeeld gebaseerd op [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) dat binaire RPC- en captcha-interfaces uitvoert in Cloudflare Workers Wasm-GC, en via `cloudflare:sockets` PostgreSQL- en Valkey-nodes detecteert (geen statische bestanden gehost).

Dynamische verzoeken gaan via een niet-JSPI-callbackbrug naar MoonBit-coroutines, waarmee een bedrijfsrouting en failover over meerdere nodes worden gerealiseerd die overeenkomt met de native entry point.

Voor frontend-integratie (bijv. `Captcha.hix`), voer `bun dev` uit in `~/rs/any/webc` en gebruik dit in combinatie met `bun demo/cf/dev.js`, dat standaard luistert op poort `18762`.

## Architectuur en hergebruik

- Cross-target probe-adaptatiebibliotheek [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): kapselt de parsing van `PG_URL` en `VK_URL` en de detectielogica voor meerdere nodes, en wordt gezamenlijk aangeroepen door dit voorbeeld en [demo/native](https://github.com/anydb-run/api/tree/main/demo/native)
- Entry-pointlijm [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): registreert bij module-initialisatie `@cf_sock.init_cf_sockets()`, `@demo_db.register()` en de routingfabriek, en exporteert `cf_on` en `http_start` naar de host
- Socket-bridge-entry point [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): op basis van een pure HTTP-bridge wordt `cloudflare:sockets` gemonteerd, waarna [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) verzoeken rechtstreeks doorstuurt naar de bruggelaag.
- Gemeenschappelijke scripts en testhulp: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) is verantwoordelijk voor de codering en decodering van binaire frames en de parsing van functie-identificatoren, [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) stelt de `workerd`-uitvoeringsdirectory samen, [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) biedt een lokale simulatiedienst

## Prestatie- en omvangsoptimalisatie

- Inline SIMD128-instructies: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) schakelt [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) in voor de `wasm`- en `wasm-gc`-targets en versnelt het ophalen van bytes uit buffers met behulp van `@simd`-vectorinstructies
- Uniforme optimalisatie-instellingen: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) en [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) onderhouden de set features die door Cloudflare Workers wordt ondersteund; [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) en [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js) schakelen deze standaard in
- Balans tussen release-afsnijding en debuggen: Release-builden schakelen `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` en `--strip-*` in om debug-secties te verwijderen; Debug-builden gebruiken `-O1 -g` om debugsymbolen te behouden, en het script ondersteunt het overschrijven van het optimalisatieniveau met `--opt`
- Optimalisatie van strings tijdens het linken: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) schakelt `use-js-builtin-string` en `imported-string-constants` in, en verkleint samen met `wasm_esm_integration_builtins` de omvang van de stringbrug

## Configuratie-instructies

- Naam van de target-Worker: exporteer `CF_NAME` in de lokale `demo/cf/conf/cf/CF.js` of overschrijf deze via de omgevingsvariabele `CF_WORKER_NAME`; als deze niet is geconfigureerd, wordt teruggevallen op [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js)
- Interface-credentiaals: exporteer `CF_TOKEN` en `CF_ID` in `~/.config/token/cf.js`
- Database- en cacheprobing: stel `PG_URL` en `VK_URL` in in `demo/cf/conf/cf/env.js` of via omgevingsvariabelen; scheid meerdere peer-nodes met een komma (,), [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) herkent deze als `secret_text` en uploadt en bindt ze

```sh
# Voorbeeld van een verbindingsstring voor meerdere nodes
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## Uitvoering en implementatie

```sh
# Voer end-to-endtests uit die demo/native en demo/cf dekken (valideert SIMD128, RPC, captcha en failover)
bun test ./demo/test.js

# Start de lokale workerd-ontwikkelingsserver (luistert standaard op http://127.0.0.1:18762)
bun demo/cf/dev.js

# Compileer de output respectievelijk met de optimalisatieniveaus Debug en Release
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# Optimaliseer het pakket, upload en implementeer op Cloudflare Workers en voer de online verificatie uit
bun demo/cf/dist.js
```
