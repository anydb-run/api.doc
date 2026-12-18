# demo/cf

[hix/core](https://github.com/anydb-run/api/tree/main/hix/core) oinarritutako atzeko aldeko adibide bat, Cloudflare Workers Wasm-GC-n binary RPC eta egiaztapen-kode interfazeak exekutatzen dituena, eta `cloudflare:sockets` bidez PostgreSQL eta Valkey nodoak detektatzen dituena (fitxategi estatikoak ez hostatuz).

Eskaera dinamikoak JSPI ez den itzulketa-ordokizunen sildairen bidez MoonBit korutinara sartzen dira, jatorrizko sarrerarekin bat datorren negozio-bideratzea eta nodo anitzeko hutsegite-aldaketa gauzatzeko.

Aurrealdeko integratze-erreikuntzeko (adibidez, `Captcha.hix`), exekutatu `bun dev` `~/rs/any/webc` direktorioan, eta erabili `bun demo/cf/dev.js` aplikazioarekin batera, honek berez `18762` ataka entzuten duena.

## Arkitektura eta berrerabilera

- Helburu anitzeko probetarako egokitzapen-liburutegia [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): `PG_URL` eta `VK_URL` analisatzea eta nodo anitzeko detekzio-logika kapsulatzen ditu; adibide honek eta [demo/native](https://github.com/anydb-run/api/tree/main/demo/native) elkarrekin deitu dezakete
- Sarrerako itsasgarri [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): modulua hasitzean `@cf_sock.init_cf_sockets()`, `@demo_db.register()` eta bideratze-fabrika erregistratzen ditu, eta etxekidera `cf_on` eta `http_start` esportatzen ditu
- Socket-sildairaren sarrera [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): HTTP sildai hutsean `cloudflare:sockets` muntatzen du, eta [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) aplikazioak eskaerak zuzenean bidaltzen ditu sildai-geruzara
- Eskuizkribu komunak eta probetarako laguntza: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) binario-markoen enkodaketa-dekodaketaz eta funtzio-identifikatzailearen analisiaz arduratzen da, [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) `workerd` exekuzio-direktorioa osatzen du, eta [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) tokiko simulazio-zerbitzuak eskaintzen ditu

## Errendimenduaren eta tamainaren optimizazioa

- Lineako SIMD128 instrukzioak: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) `wasm` eta `wasm-gc` helburuetan [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) aktibatzen du, `@simd` bektore-instrukzioen bidez buferretako byteen bilaketa azeleratuz
- Optimizazio-prezeta bateratua: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) eta [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) Cloudflare Workers-ek onartzen dituen ezaugarri-multzoa mantentzen du, eta [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) eta [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js) lehenetsita aktibatzen ditu
- Argitalpeneko mozketa eta depurazioaren arteko oreka: Release konpilazioak `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` eta `--strip-*` aukerak aktibatzen ditu depurazio-segmentuak kentzeko; Debug konpilazioak `-O1 -g` erabiltzen ditu depurazio-sinboloak mantentzeko, eta eskuizkribuek `--opt` bidez optimizazio-maila gainidazteko aukera ematen dute
- Estekaldiko kateen optimizazioa: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) `use-js-builtin-string` eta `imported-string-constants` aktibatzen ditu; `wasm_esm_integration_builtins`-ekin batera, kateen sildariaren tamaina murrizten du

## Konfigurazio-oharrak

- Helburuko Worker-ren izena: tokiko `demo/cf/conf/cf/CF.js` fitxategian `CF_NAME` esportatu, edo `CF_WORKER_NAME` ingurune-aldagaiaren bidez gainidatzi; konfiguratu gabe egon ezean, [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js) fitxategira itzuliko da
- Interfazearen acreditazioak: `~/.config/token/cf.js` fitxategian `CF_TOKEN` eta `CF_ID` esportatu
- Datu-baseen eta cachearen detekzioa: `demo/cf/conf/cf/env.js` fitxategian edo ingurune-aldagaiekin ezarri `PG_URL` eta `VK_URL`; nodo pareko anitzentzat, erabili koma ingelesez bereizteko, [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) fitxategiak `secret_text` gisa identifikatu eta igo egingo du, lotuta

```sh
# Nodo anitzeko konexio-katearen adibidea
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## Exekuzioa eta hedapena

```sh
# Exekutatu demo/native eta demo/cf estaldura duten muturretik muturrerako probak (SIMD128, RPC, egiaztapen-kodea eta hutsegite-aldaketa egiaztatzeko)
bun test ./demo/test.js

# Abiarazi tokiko workerd garapen-zerbitzua (berez http://127.0.0.1:18762 ataka entzuten du)
bun demo/cf/dev.js

# Konpilatu produktuak Debug eta Release optimizazio-mailetan, bakoitza bere aldetik
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# Paketatu eta optimizatu, igo Cloudflare Workers-era, eta exekutu lineako egiaztapena
bun demo/cf/dist.js
```
