# demo/cf

Bakgrunnsdæmi sem keyrir tvíundar-RPC og gátatákn gáttir á Cloudflare Workers Wasm-GC byggð á [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), og skoðar PostgreSQL og Valkey hnuta með `cloudflare:sockets` (ekki starfrækir kyrrkennigögn).

Dýnamísk skilabo fara gegnum ekki-JSPI afspjallsbrú inn í MoonBit samhæfða og útfæra viðskiptaleiðsögn og fjölhnúta skiptan við ofbrot sem samsvarar upprunalegum inngangi.

Framenda samstillingsprufur (t.d. `Captcha.hix`) — keyrðu `bun dev` í `~/rs/any/webc` og notaðu ásamt `bun demo/cf/dev.js` (hlustar sjálfkrafa á höfuðgögn `18762`).

## Arkitektúr og endurnýting

- Markþverandi prófunarstiku-aðlöpunarbókasafn [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): Pakkar upp `PG_URL` og `VK_URL` greiningu og fleiri hnúta prófunarréttindi, notað bæði í þessu dæmi og í [demo/native](https://github.com/anydb-run/api/tree/main/demo/native)
- Aðgöngupunktskleister [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): Skráir `@cf_sock.init_cf_sockets()`, `@demo_db.register()` og leiðsluversmiðju við eininguhefjun og útflýtur `cf_on` og `http_start` til hýsisins
- Inngangur skilgögnbrúar [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): berr `cloudflare:sockets` á hreinni HTTP brú; [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) ferjar skilabo beint á brúslóðina
- Almennar skriftur og prófunaraðstoð: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) sér um kóðun og afkóðun tvíundarramma og greiningu fallmerkja, [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) setur saman keyrsluskráasafn `workerd`, og [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) býður upp á staðbundna hermda þjónustu

## Afköst og stærðhagræðing

- Innfelldar SIMD128-tilskipanir: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) virkjar [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) fyrir `wasm`- og `wasm-gc`-markmið og nýtir `@simd`-vigurtilskipanir til að hraða leit að bætum í minnispúðum
- Sameiginleg hagræðingarsnið: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) og [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) halda utan um eiginleikamengi sem Cloudflare Workers styður, og eru [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) og [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js) virkjuð sem staðgildi
- Jafnvægi milli útgáfuskörunar og villuleitnar: Release-smíði virkjar `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` og `--strip-*` til að fjarlægja villuleitargögn; Debug-smíði notar `-O1 -g` til að varðveita villuleitarmerk og skriftin styður `--opt` til að yfirskipta hagræðingarstigi
- Strengjahagræðing á tengitíma: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) virkjar `use-js-builtin-string` og `imported-string-constants` ásamt `wasm_esm_integration_builtins` til að minnka stærð strengjabrúarinnar

## Stillingar

- Nafn mark-Worker: Flýtið `CF_NAME` út í staðbundnu `demo/cf/conf/cf/CF.js` eða yfirskiptið með umhverfisbreytunni `CF_WORKER_NAME`; ef ekki er stillt er farið aftur til [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js)
- Auðkenningar viðmiðs: Flýtið `CF_TOKEN` og `CF_ID` út í `~/.config/token/cf.js`
- Gagnagrunns- og geymslugreining: Stilltu `PG_URL` og `VK_URL` í `demo/cf/conf/cf/env.js` eða umhverfisbreytum. Fjöldi jafngildra hnuta skal skilgreindur með enskum kommum. [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) greinir þá sem `secret_text` og hleður þeim upp og tengir.

```sh
# Dæmi um tengingarlínu fyrir fleiri hnúta
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## Keyrsla og útfærsla

```sh
# Keyrir endalok-prufur sem koma yfir demo/native og demo/cf (prufar SIMD128, RPC, gátatákn og ofbrotaskiptan)
bun test ./demo/test.js

# Keyrir staðvörðum workerd þróunartjónu (hlustar sjálfkrafa á http://127.0.0.1:18762)
bun demo/cf/dev.js

# Smíðaðu útkomu með Debug- og Release-háttum
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# Pakkaðu og hámarkaðu, hleddu upp á Cloudflare Workers og keyrðu próf á netinu
bun demo/cf/dist.js
```
