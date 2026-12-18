# demo/cf

Exemplu de backend bazat pe [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), care rulează interfețele de RPC binar și captcha pe Cloudflare Workers Wasm-GC, cu detectarea nodurilor PostgreSQL și Valkey prin `cloudflare:sockets` (fără hosting de fișiere statice).

Cereri dinamice sunt transferate către co-rutinile MoonBit printr-un pod de callback non-JSPI, asigurând rutarea de afaceri identică cu intrarea nativă și comutarea la avarie între multiple noduri.

Pentru depanarea integrată a frontendului (de ex. `Captcha.hix`), rulați `bun dev` în `~/rs/any/webc` împreună cu `bun demo/cf/dev.js`, care ascultă implicit pe portul `18762`.

## Arhitectură și reutilizare

- Bibliotecă de adaptare pentru sonde multi-țintă [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): încapsulează analiza `PG_URL` și `VK_URL`, precum și logica de detectare multi-nod, fiind apelată comun de acest exemplu și de [demo/native](https://github.com/anydb-run/api/tree/main/demo/native)
- Cod de legătură pentru punctul de intrare [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): la inițializarea modulului înregistrează `@cf_sock.init_cf_sockets()`, `@demo_db.register()` și fabrica de rutare, exportând către gazdă `cf_on` și `http_start`
- Intrarea podului de soclu [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): montează `cloudflare:sockets` pe baza unui pod HTTP pur, iar [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) redirecționează direct cererile către stratul de pod.
- Scripturi comune și instrumente de testare: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) se ocupă de codarea/decodarea cadrelor binare și de analiza identificatorilor de funcții, [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) asamblează directorul de rulare `workerd`, iar [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) oferă servicii simulate local

## Optimizarea performanței și a dimensiunii

- Instrucțiuni SIMD128 incluse inline: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) activează [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) pentru țintele `wasm` și `wasm-gc`, accelerând extragerea de bytes din buffer prin instrucțiunile vectoriale `@simd`
- Pre-setări unificate de optimizare: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) și [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) mențin setul de caracteristici suportate de Cloudflare Workers, fiind activate implicit de [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) și [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js)
- Tăiere la publicare și echilibru cu depanarea: build-ul Release activează `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` și `--strip-*` pentru a elimina secțiunile de depanare; build-ul Debug folosește `-O1 -g` pentru a păstra simbolurile de depanare, iar scriptul permite suprascrierea nivelului de optimizare prin `--opt`
- Optimizarea șirurilor la legare: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) activează `use-js-builtin-string` și `imported-string-constants`, reducând dimensiunea bridge-ului de șiruri în combinație cu `wasm_esm_integration_builtins`

## Descrierea configurației

- Numele Worker-ului țintă: exportați `CF_NAME` în fișierul local `demo/cf/conf/cf/CF.js` sau suprascrieți-l prin variabila de mediu `CF_WORKER_NAME`; dacă nu este configurat, se revine la [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js)
- Date de autentificare pentru interfață: exportați `CF_TOKEN` și `CF_ID` în `~/.config/token/cf.js`
- Detectarea bazei de date și a cache-ului: setați `PG_URL` și `VK_URL` în `demo/cf/conf/cf/env.js` sau prin variabile de mediu; pentru mai multe noduri egale, separați-le prin virgulă engleză; [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) le va recunoaște ca `secret_text` și le va încărca pentru asociere

```sh
# Exemplu de șir de conexiune pentru mai multe noduri
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## Rulare și implementare

```sh
# Rulare teste end-to-end care acoperă demo/native și demo/cf (verifică SIMD128, RPC, captcha și comutarea la avarie)
bun test ./demo/test.js

# Pornire serviciu de dezvoltare workerd local (ascultă implicit pe http://127.0.0.1:18762)
bun demo/cf/dev.js

# Compilați produsele la nivelurile de optimizare Debug și Release
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# Optimizați pachetul, încărcați-l și implementați-l pe Cloudflare Workers, apoi rulați verificarea online
bun demo/cf/dist.js
```
