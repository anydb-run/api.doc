# demo/cf

Primjer backenda na temelju [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) koji u Cloudflare Workers Wasm-GC okruženju pokreće binarni RPC i sučelja za captcha, a putem `cloudflare:sockets` detektira čvorove PostgreSQLa i Valkeyja (bez pohrane statičnih datoteka).

Dinamički zahtjevi putem mosta s povratnim pozivima koji ne koristi JSPI ulaze u MoonBitove koreutine, čime se ostvaruje usmjeravanje poslovnih zahtjeva i preklop na više čvorova pri neispravnosti, identično izvornom ulazu.

Za zajedničko testiranje prednjeg kraja (npr. `Captcha.hix`) pokrenite `bun dev` u `~/rs/any/webc` i koristite uz `bun demo/cf/dev.js`, koji se prema zadanim postavkama osluškuje na priključku `18762`.

## Arhitektura i ponovna uporaba

- Biblioteka za prilagodbu sondi za više ciljeva [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): enkapsulira razrješavanje `PG_URL` i `VK_URL` te logiku otkrivanja više čvorova, a zajednički je pozivaju ovaj primjer i [demo/native](https://github.com/anydb-run/api/tree/main/demo/native)
- Ljepljivi kod ulazne točke [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): pri inicijalizaciji modula registrira `@cf_sock.init_cf_sockets()`, `@demo_db.register()` i tvornicu usmjeravanja te domaćinu izvozi `cf_on` i `http_start`
- Ulazni most za utičnice [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): na temelju čistog HTTP mosta ugrađuje `cloudflare:sockets`, a [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) izravno proslijeđuje zahtjeve sloju mosta
- Zajedničke skripte i pomoćni alati za testiranje: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) zadužen je za kodiranje i dekodiranje binarnih okvira te razrješavanje oznaka funkcija, [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) sastavlja radni direktorij `workerd`, a [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) pruža lokalnu simuliranu uslugu

## Optimizacija performansi i veličine

- Ugrađene SIMD128 instrukcije: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) za ciljeve `wasm` i `wasm-gc` uključuje [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) te pomoću vektorskih instrukcija `@simd` ubrzava pretraživanje bajtova u međuspremniku
- Jedinstvene unaprijed postavljene optimizacije: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) i [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) održavaju skup značajki koje podržava Cloudflare Workers, a [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) i [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js) omogućuju ih prema zadanim postavkama
- Ravnoteža između izbacivanja u verziji za objavu i debugiranja: kompilacija Release uključuje `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` i `--strip-*` za uklanjanje debugerskih odjeljaka; kompilacija Debug koristi `-O1 -g` kako bi zadržala debugerske simbole, a skripta podržava `--opt` za prekrivanje razine optimizacije
- Optimizacija nizova tijekom povezivanja: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) uključuje `use-js-builtin-string` i `imported-string-constants`, a u kombinaciji s `wasm_esm_integration_builtins` smanjuje veličinu mosta za nizove

## Upute za konfiguraciju

- Naziv ciljnog Workera: izvezite `CF_NAME` u lokalnoj datoteci `demo/cf/conf/cf/CF.js` ili ga prekrijte okolišnom varijablom `CF_WORKER_NAME`; ako nije konfiguriran, vraća se na [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js)
- Uvjerenja za sučelje: izvezite `CF_TOKEN` i `CF_ID` u datoteci `~/.config/token/cf.js`
- Istraživanje baze podataka i predmemorije: u `demo/cf/conf/cf/env.js` ili u varijablama okruženja postavite `PG_URL` i `VK_URL`, za više ravnopravnih čvorova razdvojite ih engleskim zarezom, a [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) prepoznat će ih kao `secret_text` i vezu za upload

```sh
# Primjer niza za povezivanje više čvorova
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## Pokretanje i implementacija

```sh
# Pokreni end-to-end testove koji pokrivaju demo/native i demo/cf (provjeravanje SIMD128, RPC, captcha i preklopa pri neispravnosti)
bun test ./demo/test.js

# Pokreni lokalni razvojni servis workerd (prema zadanim postavkama osluškuje http://127.0.0.1:18762)
bun demo/cf/dev.js

# Kompajlirajte proizvode zasebno s razinama optimizacije Debug i Release
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# Spakirajte, optimizirajte, prenijelite na Cloudflare Workers i pokrenite provjeru u proizvodnom okruženju
bun demo/cf/dist.js
```
