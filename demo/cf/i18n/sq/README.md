# demo/cf

Shembull backendi bazuar në [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), që ekzekuton RPC binar dhe ndërfata të captcha-s në Cloudflare Workers Wasm-GC, dhe zbulon nëpërkundësit PostgreSQL dhe Valkey përmes `cloudflare:sockets` (nuk strehon skedarë statikë).

Kërkesat dinamike hyjnë në koregjet e MoonBit përmes mostarit jo-JSPI me thirrje të kthimta, duke realizuar rrugëzimin e biznesit identik me hyrjen natyrale dhe failover-in me shumë nëpërkundësish.

Për bashkëtestimin e front-end-it (p.sh. `Captcha.hix`), ekzekutoni `bun dev` në `~/rs/any/webc`, së bashku me `bun demo/cf/dev.js` që dëgjon në portin `18762` si parazgjedhje.

## Arkitektura dhe ripërdorimi

- Libraria e përshtatjes së sondave për shumë objektivë [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): kapsulon analizimin e `PG_URL` dhe `VK_URL`, si dhe logjikën e zbulimit të shumë nyjeve; përdoret si nga ky shembull, ashtu edhe nga [demo/native](https://github.com/anydb-run/api/tree/main/demo/native)
- Kodi lidhës i hyrjes [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): gjatë inicializimit të modulit regjistron `@cf_sock.init_cf_sockets()`, `@demo_db.register()` dhe fabrikën e rrugëtimeve, dhe eksporton `cf_on` dhe `http_start` te mikpritësi
- Hyrja e mostarit të soketeve [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): monton `cloudflare:sockets` mbi mostarin e HTTP-it të pastër, dhe [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) përcoll kërkesat drejtpërdrejt te shtresa e mostarit
- Skriptet publike dhe ndihmësit për testimin : [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) merret me kodimin dhe dekodimin e kuadrove binare si dhe me analizën e identifikuesve të funksioneve, [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) monton direktorin e ekzekutimit të `workerd`, [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) ofron shërbimin simulues lokal

## Optimizimi i performancës dhe i madhësisë

- Urdhërat SIMD128 të integruara : [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) aktivizon [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) për objektivat `wasm` dhe `wasm-gc`, duke përdorur udhëzimet vektoriale `@simd` për të përshpejtuar kërkimin e bajteve në tampon
- Paracaktimet e përbashkëta të optimizimit : [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) dhe [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) mirëmbajnë bashkësinë e veçorive të mbështetura nga Cloudflare Workers, të cilat aktivizohen si parazgjedhje nga [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) dhe [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js)
- Balanca mes prerjes për publikim dhe debugimit : Ndërtimi Release aktivizon `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` dhe `--strip-*` për të hequr segmentet e debugimit; ndërtimi Debug përdor `-O1 -g` për të ruajtur simbolet e debugimit, dhe skripti mbështet mbulesën e nivelit të optimizimit me `--opt`
- Optimizimi i vargjeve gjatë lidhjes : [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) aktivizon `use-js-builtin-string` dhe `imported-string-constants` dhe, në bashkëpunim me `wasm_esm_integration_builtins`, zvogëlon madhësinë e urës së vargjeve

## Shpjegimi i konfigurimit

- Emri i Worker-it synuar : Eksportoni `CF_NAME` në `demo/cf/conf/cf/CF.js` lokal ose mbuloni atë me ndryshoren e mjedisit `CF_WORKER_NAME`; kur nuk konfigurohet, kthehet te [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js)
- Kredencialet e ndërfaqes : Eksportoni `CF_TOKEN` dhe `CF_ID` në `~/.config/token/cf.js`
- Zbulimi i bazës së të dhënave dhe i keshës: Vendosni `PG_URL` dhe `VK_URL` në `demo/cf/conf/cf/env.js` ose në ndryshoret e mjedisit; për disa nyje të barabarta, ndahini me presje angleze, [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) do t’i njohë si `secret_text` dhe do t’i ngarkojë-përputhet.

```sh
# Shembull i vargut të lidhjes për disa nyje
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## Vrapja dhe vendosja

```sh
# Ekzekuton testet skalar-skar që mbulojnë demo/native dhe demo/cf (verifikon SIMD128, RPC, captcha-n dhe failover-in)
bun test ./demo/test.js

# Nis shërbimin zhvillimor lokal workerd (si parazgjedhje dëgjon http://127.0.0.1:18762)
bun demo/cf/dev.js

# Kompiloni produktet veçmas me nivelet e optimizimit Debug dhe Release
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# Paketo, optimizo, ngarko dhe vendos në Cloudflare Workers, pastaj ekzekuto verifikimin në prodhim
bun demo/cf/dist.js
```
