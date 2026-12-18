# demo/cf

Et backend-eksempel basert på [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) som kjører binære RPC- og captcha-grensesnitt på Cloudflare Workers Wasm-GC, og som bruker `cloudflare:sockets` til å oppdage PostgreSQL- og Valkey-noder (hoster ikke statiske filer).

Dynamiske forespørsler sendes inn i MoonBit-korutiner via en JSPI-fri callback-bro, noe som gir samme forretningsruting og feilover mellom flere noder som den native inngangen.

For frontend-samsynkronisering (for eksempel `Captcha.hix`), kjør `bun dev` i `~/rs/any/webc` sammen med `bun demo/cf/dev.js`, som som standard lytter på port `18762`.

## Arkitektur og gjenbruk

- Plattformuavhengig probeadapterbibliotek [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): Pakker inn fortolkning av `PG_URL` og `VK_URL` samt logikk for oppdagelse av flere noder, og brukes både i dette eksemplet og i [demo/native](https://github.com/anydb-run/api/tree/main/demo/native).
- Inngangslim [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): Registrerer `@cf_sock.init_cf_sockets()`, `@demo_db.register()` og routingfabrikken under modulinitialisering, og eksporterer `cf_on` og `http_start` til verten.
- Sokkelbro-inngang [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): Monterer `cloudflare:sockets` på en ren HTTP-bro, slik at [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) videresender forespørsler direkte til bro-laget
- Felles skript og testhjelpemidler: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) håndterer koding og avkoding av binære rammer samt fortolkning av funksjonsidentifikatorer, [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) setter sammen `workerd`-kjøringskatalogen, og [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) tilbyr en lokal simuleringstjeneste.

## Ytelses- og størrelsesoptimalisering

- Inline SIMD128-instruksjoner: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) aktiverer [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) for `wasm`- og `wasm-gc`-mål og bruker `@simd`-vektorinstruksjoner til å akselerere byteoppslag i buffere.
- Enhetlige optimaliseringsforhåndsinnstillinger: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) og [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) vedlikeholder funksjonssettet som støttes av Cloudflare Workers, mens [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) og [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js) aktiverer dem som standard.
- Avveining mellom produksjonskapping og feilsøking: Produksjonsbygg aktiverer `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` og `--strip-*` for å fjerne feilsøkingseksjoner; feilsøkingsbygg bruker `-O1 -g` for å bevare feilsøkingssymboler, og skriptet støtter å overskrive optimaliseringsnivået med `--opt`.
- Optimalisering av strenger under lenking: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) aktiverer `use-js-builtin-string` og `imported-string-constants`, og reduserer størrelsen på strengbroer i kombinasjon med `wasm_esm_integration_builtins`.

## Konfigurasjonsveiledning

- Navn på mål-Worker: Eksporter `CF_NAME` i lokale `demo/cf/conf/cf/CF.js`, eller overskriv den med miljøvariabelen `CF_WORKER_NAME`. Hvis den ikke er konfigurert, brukes [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js) som standard.
- API-legitimasjon: Eksporter `CF_TOKEN` og `CF_ID` i `~/.config/token/cf.js`.
- Database- og cache-deteksjon: Angi `PG_URL` og `VK_URL` i `demo/cf/conf/cf/env.js` eller i miljøvariablene. Flere likeverdige noder skilles med engelske kommaer. [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) gjenkjenner dem som `secret_text` og laster dem opp og binder dem.

```sh
# Eksempel på tilkoblingsstreng for flere noder
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## Kjøring og distribusjon

```sh
# Kjør ende-til-ende-tester som dekker demo/native og demo/cf (validerer SIMD128, RPC, captcha og feilover)
bun test ./demo/test.js

# Start den lokale workerd-utviklingstjenesten (lytter som standard på http://127.0.0.1:18762)
bun demo/cf/dev.js

# Kompiler produktene med henholdsvis Debug- og Release-optimaliseringsnivå
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# Pakk og optimaliser, last opp og distribuer til Cloudflare Workers, og kjør validering i produksjon
bun demo/cf/dist.js
```
