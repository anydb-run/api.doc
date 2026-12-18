# demo/cf

Eit backend-døme basert på [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) som køyrer binært RPC- og CAPTCHA-grensesnitt i Cloudflare Workers Wasm-GC, og som bruker `cloudflare:sockets` til å oppdage PostgreSQL- og Valkey-nodar (utan å hoste statiske filer).

Dynamiske førespurnader går via ein ikkje-JSPI-kalltilbake-bro inn i MoonBit-korutinar, noko som gjev same forretningsruting og fleirnod-feilomkopling som den native inngangen.

For frontend-samanarbeid (til dømes `Captcha.hix`) køyr `bun dev` i `~/rs/any/webc` saman med `bun demo/cf/dev.js`, som standard lyttar på port `18762`.

## Arkitektur og gjenbruk

- Plattformuavhengig sondebibliotek [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): Kapslar fortolkinga av `PG_URL` og `VK_URL` samt fleirnodeoppdagingslogikk, og kan kallast av både dette dømet og [demo/native](https://github.com/anydb-run/api/tree/main/demo/native)
- Limkode for inngangen [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): Når modulen initialiserast, registrerer ein `@cf_sock.init_cf_sockets()`, `@demo_db.register()` og rutefabrikken, og eksporterer `cf_on` og `http_start` til verten
- Sokkelbro-inngang [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): Monterer `cloudflare:sockets` på den reine HTTP-broa, slik at [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) videresender førespurnader direkte til bro-laget
- Felles skript og testhjelpemiddel: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) handterer koding og dekoding av binære ramar og fortolking av funksjonsidentifikatorar, [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) set saman `workerd`-køyringskatalogen, og [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) tilbyr ein lokal simulert teneste

## Optimalisering av ytse og storleik

- Inline SIMD128-instruksjonar: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) aktiverer [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) for måla `wasm` og `wasm-gc`, og nyttar vektorinstruksjonane frå `@simd` til å akselerere henting av byte i bufferar
- Samla optimaliseringsførehandsinnstilling: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) og [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) vedlikeheld funksjonssettet som Cloudflare Workers støttar, medan [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) og [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js) aktiverer dei som standard
- Balanse mellom produksjonskutting og feilsøking: Produksjonsbygg aktiverer `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` og `--strip-*` for å fjerne feilsøkingseiningar; feilsøkingbygg nyttar `-O1 -g` for å behalde feilsøkingssymbol, og skriptet støttar `--opt` for å overskrive optimaliseringsnivået
- Optimalisering av strengar under lenking: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) slår på `use-js-builtin-string` og `imported-string-constants`, og reduserer storleiken på strengbroa saman med `wasm_esm_integration_builtins`

## Konfigurasjonsopplysningar

- Namn på mål-Worker: Eksporter `CF_NAME` frå den lokale filen `demo/cf/conf/cf/CF.js`, eller overskriv han med miljøvariabelen `CF_WORKER_NAME`. Dersom han ikkje er konfigurert, fell ein tilbake til [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js)
- Grensesnittreferansar: Eksporter `CF_TOKEN` og `CF_ID` frå `~/.config/token/cf.js`
- Database- og hurtigbufferdeteksjon: Set `PG_URL` og `VK_URL` i `demo/cf/conf/cf/env.js` eller som miljøvariablar. Fleire likeverdige nodar skiljast med komma, og [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) identifiserer dei som `secret_text`, lastar dei opp og bind dei

```sh
# Døme på tilkoplingsstreng for fleire nodar
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## Køyring og utrulling

```sh
# Kjør ende-til-ende-testar som dekkjer demo/native og demo/cf (validerer SIMD128, RPC, CAPTCHA og feilomkopling)
bun test ./demo/test.js

# Start den lokale workerd-utviklingstenesta (lyttar standard på http://127.0.0.1:18762)
bun demo/cf/dev.js

# Kompiler artefaktane kvar for seg med optimaliseringsnivåa Debug og Release
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# Pakk og optimaliser, last opp og rull ut til Cloudflare Workers, og køyr validering i produksjonsmiljøet
bun demo/cf/dist.js
```
