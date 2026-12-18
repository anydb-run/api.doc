# demo/cf

[hix/core](https://github.com/anydb-run/api/tree/main/hix/core) alapját hasznosító háttérrendszer-példa, amely bináris RPC- és captcha-szolgáltatási interfészeket futtat a Cloudflare Workers Wasm-GC környezetében, és a `cloudflare:sockets` segítségével felderíti a PostgreSQL- és Valkey-csomópontokat (statisztikus fájlokat nem szolgál fel).

A dinamikus kérések JSPI nélküli visszahívási hidakon keresztül jutnak el a MoonBit-gorutinokhoz, így az eredeti belépési ponttal azonos üzleti útvonalválasztást és többcsomópontos hibatűrő átkapcsolást biztosítanak.

Frontend-összefogás (pl. `Captcha.hix`) esetén a `~/rs/any/webc` könyvtárban futtassa a `bun dev` parancsot, és használja együtt a `18762` porton figyelő `bun demo/cf/dev.js` fejlesztői szerverrel.

## Architektúra és újrahasznosíthatóság

- Célfüggetlen szondázási adaptációs könyvtár [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): a `PG_URL` és `VK_URL` értelmezését, valamint a többcsomópontos szondázás logikáját fogja össze egy egységbe, ezt a példát és a [demo/native](https://github.com/anydb-run/api/tree/main/demo/native) egyaránt használhatja.
- Belépési összekötő kód [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): a modul inicializálásakor regisztrálja az `@cf_sock.init_cf_sockets()`, az `@demo_db.register()` és az útvonalválasztó gyárat, továbbá exportálja a gazdának szánt `cf_on` és `http_start` elemeket.
- A socket-híd belépési pontja: [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js) – a tisztán HTTP-alapú híd bővítésével csatlakoztatja a `cloudflare:sockets` szolgáltatást, a [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) pedig közvetlenül továbbítja a kéréseket a híd rétegéhez.
- Közös szkriptek és tesztsegédprogramok: a [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) a bináris keretek kódolását és dekódolását, valamint a függvényazonosítók értelmezését végzi, a [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) összeállítja a `workerd` futtatókönyvtárát, a [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) pedig helyi szimulált szolgáltatást biztosít.

## Teljesítmény- és méretoptimalizálás

- Inline SIMD128-utasítások: a [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) a `wasm` és `wasm-gc` célok esetén engedélyezi a [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) használatát, és `@simd` vektorutasításokkal gyorsítja a pufferbájtok lekérését.
- Egységes optimalizálási előbeállítások: a [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) és a [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) karbantartja a Cloudflare Workers által támogatott funkciókészletet, amelyet a [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) és a [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js) alapértelmezés szerint engedélyez.
- Kiadási vágás és hibakeresési egyensúly: A Release-kompiláció `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` és `--strip-*` kapcsolókkal eltávolítja a hibakeresési szakaszokat; a Debug-kompiláció `-O1 -g` beállításokkal megőrzi a hibakeresési szimbólumokat, a szkript pedig `--opt` kapcsolóval felülírhatja az optimalizálási szintet
- Hivatkozási időszaki karakterlánc-optimalizálás: A [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) engedélyezi a `use-js-builtin-string` és az `imported-string-constants` beállításokat, amelyek a `wasm_esm_integration_builtins` segítségével csökkentik a karakterlánc-átvezetés méretét

## Konfigurációs ismertető

- Cél Worker neve: A helyi `demo/cf/conf/cf/CF.js` fájlban exportálja a `CF_NAME` változót, vagy a `CF_WORKER_NAME` környezetváltozóval írja felül; konfigurálás nélkül a [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js) fájl értéke kerül alkalmazásra
- Interfészhitelesítő adatok: A `~/.config/token/cf.js` fájlban exportálja a `CF_TOKEN` és a `CF_ID` változókat
- Adatbázis- és gyorsítótár-érzékelés: Állítsa be a `PG_URL` és `VK_URL` értékeket a `demo/cf/conf/cf/env.js` fájlban vagy környezeti változókon keresztül. Több egyenrangú csomópont esetén használjon angol vesszőt elválasztónak; a [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) `secret_text` néven ismeri fel ezeket, majd feltölti és hozzárendeli.

```sh
# Példa többcsomópontos kapcsolati karakterláncra
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## Futtatás és üzembe helyezés

```sh
# Végrehajtja a demo/native és a demo/cf modulokra kiterjedő végponttól végpontig terjedő tesztet (a SIMD128, az RPC, a captcha és a hibatűrő átkapcsolás ellenőrzésével)
bun test ./demo/test.js

# Elindítja a helyi workerd fejlesztői szolgáltatást (alapértelmezés szerint a http://127.0.0.1:18762 címen figyel)
bun demo/cf/dev.js

# A termékek fordítása külön-külön Debug és Release optimalizálási szinten
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# Csomagolás, optimalizálás, feltöltés és üzembe helyezés a Cloudflare Workers szolgáltatásban, valamint online ellenőrzés futtatása
bun demo/cf/dist.js
```
