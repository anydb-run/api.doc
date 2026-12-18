# demo/cf

Pamatojoties uz [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), šis ir aizmugresdaļas risinājuma piemērs, kas Cloudflare Workers Wasm-GC vidē izpilda bināros RPC un captcha saskarnes, kā arī izmanto `cloudflare:sockets`, lai noteiktu PostgreSQL un Valkey mezglus (statiskie faili netiek mitināti).

Dinamiskie pieprasījumi, izmantojot ne-JSPI atgriezenisko saites tiltu, tiek novirzīti uz MoonBit kordinātām, nodrošinot ar vietējo ieejas punktu identisku biznesa maršrutēšanu un vairāku mezglu kļūdu pārslēgšanu.

Priekšpuses kopīgai testēšanai (piemēram, `Captcha.hix`) norunājiet `bun dev` direktorijā `~/rs/any/webc` un izmantojiet kopā ar `bun demo/cf/dev.js`, kas noklusējuma kārtā klausās `18762` portā.

## Arhitektūra un atkārtota izmantošana

- Mērķplatformām pielāgojamā zondēšanas bibliotēka [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): ietver `PG_URL` un `VK_URL` parsēšanu, kā arī vairāku mezglu zondēšanas loģiku, ko kopīgi izmanto šis piemērs un [demo/native](https://github.com/anydb-run/api/tree/main/demo/native)
- Sākumpunkta savienojošais kods [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): moduļa inicializācijas laikā reģistrē `@cf_sock.init_cf_sockets()`, `@demo_db.register()` un maršrutēšanas rūpnīcu, kā arī eksportē saimniekprogrammai `cf_on` un `http_start`
- Sockets tilta ieejas punkts [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): uz tīra HTTP tilta pamata tiek pievienots `cloudflare:sockets`, un [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) tieši pārsūta pieprasījumus uz tilta slāni
- Kopīgie skripti un testēšanas palīglīdzekļi: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) nodrošina bināro kadru kodēšanu un dekodēšanu, kā arī funkciju identifikatoru parsēšanu, [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) saliek `workerd` izpildes direktoriju, bet [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) nodrošina lokālu simulācijas pakalpojumu

## Veiktspējas un izmēra optimizācija

- SIMD128 instrukciju iestrādāšana: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) mērķiem `wasm` un `wasm-gc` iespējo [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm), izmantojot `@simd` vektoru instrukcijas, lai paātrinātu bufera baitu meklēšanu
- Vienots optimizācijas priekšiestatījums: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) un [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) uztur Cloudflare Workers atbalstīto funkcionalitāšu kopu, un tos pēc noklusējuma iespējo [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) un [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js)
- Izpildes apjoma samazināšana un atkļūdošanas līdzsvars: Release būvē iespējoti `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` un `--strip-*`, lai noņemtu atkļūdošanas daļas; Debug būvē izmantots `-O1 -g`, lai saglabātu atkļūdošanas simbolus; skripts atbalsta `--opt`, lai pārrakstītu optimizācijas līmeni
- Saistīšanas posma virkņu optimizācija: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) iespējo `use-js-builtin-string` un `imported-string-constants`, kas kopā ar `wasm_esm_integration_builtins` samazina virkņu tiltu apjomu

## Konfigurācijas norādes

- Mērķa Worker nosaukums: lokālajā failā `demo/cf/conf/cf/CF.js` eksportējiet `CF_NAME` vai pārrakstiet to ar apkārtējās vides mainīgo `CF_WORKER_NAME`; ja nav konfigurēts, tiek izmantots [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js)
- Saskarnes autentifikācijas dati: failā `~/.config/token/cf.js` eksportējiet `CF_TOKEN` un `CF_ID`
- Datubāzes un kešatmiņas noteikšana: failā `demo/cf/conf/cf/env.js` vai sistēmas mainīgajos iestatījumos norādiet `PG_URL`, `VK_URL`; vairākus līdzvērtīgus mezglus nošķiriet ar angļu valodas komām, un [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) tos identificēs kā `secret_text` un augšupielādēs piesaistei

```sh
# Vairāku mezglu savienojuma virknes piemērs
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## Darbināšana un izvietošana

```sh
# Izpilda galu galu testus, kas pārklāj demo/native un demo/cf (pārbauda SIMD128, RPC, captcha un kļūdu pārslēgšanu)
bun test ./demo/test.js

# Palaista vietējo workerd izstrādes pakalpojumu (noklusējuma kārtā klausās http://127.0.0.1:18762)
bun demo/cf/dev.js

# Atsevišķi kompilējiet izstrādājumus ar Debug un Release optimizācijas līmeni
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# Optimizējiet iepakojumu, augšupielādējiet un izvietojiet Cloudflare Workers, pēc tam palaidiet tiešsaistes pārbaudi
bun demo/cf/dist.js
```
