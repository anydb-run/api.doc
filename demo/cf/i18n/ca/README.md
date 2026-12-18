# demo/cf

Exemple de backend basat en [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) que executa interfícies d'RPC binari i de codi de verificació a Cloudflare Workers Wasm-GC i sondeja nodes de PostgreSQL i Valkey mitjançant `cloudflare:sockets` (sense servir fitxers estàtics).

Les peticions dinàmiques entren en corrutines de MoonBit a través d'un pont de crida de retorn no JSPI, implementant enrutament de negoci coherent amb l'entrada nativa i commutació de fallada en múltiples nodes.

Per a la integració del front-end (com `Captcha.hix`), executeu `bun dev` a `~/rs/any/webc` i combineu-lo amb `bun demo/cf/dev.js`, que per defecte escolta al port `18762`.

## Arquitectura i reutilització

- Biblioteca d'adaptació de sondes multiobjectiu [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): encapsula l'anàlisi de `PG_URL` i `VK_URL` així com la lògica de detecció de múltiples nodes, i pot ser utilitzada conjuntament per aquest exemple i [demo/native](https://github.com/anydb-run/api/tree/main/demo/native)
- Codi d'enllaç d'entrada [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): durant la inicialització del mòdul registra `@cf_sock.init_cf_sockets()`, `@demo_db.register()` i la fàbrica d'encaminament, i exporta `cf_on` i `http_start` a l'host
- Entrada del pont de sòcols [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): munta `cloudflare:sockets` sobre la base del pont HTTP pur, i [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) retransmet les peticions directament a la capa de pont
- Scripts comuns i eines de prova: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) s'encarrega de la codificació i descodificació de trames binàries i de l'anàlisi d'identificadors de funcions, [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) construeix el directori d'execució de `workerd`, i [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) proporciona serveis simulats localment

## Optimització del rendiment i la mida

- Instruccions SIMD128 incrustades: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) activa [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) per als objectius `wasm` i `wasm-gc` i accelera la recuperació de bytes dels búfers mitjançant instruccions vectorials `@simd`
- Preconfiguració unificada d'optimització: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) i [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) mantenen el conjunt de funcions compatibles amb Cloudflare Workers, i [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) i [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js) les activen per defecte
- Equilibri entre retallada en publicació i depuració: la compilació de publicació activa `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` i `--strip-*` per eliminar les seccions de depuració; la compilació de depuració utilitza `-O1 -g` per conservar els símbols de depuració, i els scripts permeten sobrescriure el nivell d'optimització amb `--opt`
- Optimització de cadenes en enllaç: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) activa `use-js-builtin-string` i `imported-string-constants` i, juntament amb `wasm_esm_integration_builtins`, redueix la mida del pont de cadenes

## Descripció de la configuració

- Nom del Worker objectiu: exporteu `CF_NAME` a `demo/cf/conf/cf/CF.js` localment, o sobreescriviu-lo mitjançant la variable d'entorn `CF_WORKER_NAME`; si no està configurat, es torna a [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js)
- Credencials de la interfície: exporteu `CF_TOKEN` i `CF_ID` a `~/.config/token/cf.js`
- Detectió de bases de dades i memòria cau: configureu `PG_URL` i `VK_URL` a `demo/cf/conf/cf/env.js` o mitjançant variables d'entorn; si hi ha diversos nodes equivalents, separeu-los amb comes angleses. [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) els identificarà com a `secret_text` per a la pujada i vinculació

```sh
# Exemple de cadena de connexió per a múltiples nodes
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## Execució i desplegament

```sh
# Executeu les proves de punt a punt que cobreixen demo/native i demo/cf (validació de SIMD128, RPC, codi de verificació i commutació de fallada)
bun test ./demo/test.js

# Inicieu el servei de desenvolupament workerd local (per defecte escolta a http://127.0.0.1:18762)
bun demo/cf/dev.js

# Compila els artefactes amb els nivells d'optimització Debug i Release, respectivament
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# Empaqueta i optimitza, puja i desplega a Cloudflare Workers i executa les comprovacions en línia
bun demo/cf/dist.js
```
