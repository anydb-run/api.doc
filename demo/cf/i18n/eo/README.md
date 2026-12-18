# demo/cf

Ekzemplo de backendo bazita sur [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), kiu rulas binarajn RPC- kaj kaptĉifrajn interfacon en Cloudflare Workers Wasm-GC, kaj per `cloudflare:sockets` detektas nodojn de PostgreSQL kaj Valkey (ne gastigas statikajn dosierojn).

Dinamikaj petoj eniras MoonBit-korutinojn per ne-JSPI-rekuraĵa ponto, realigante komercan rutadon kaj plur-nodan paneŝanĝon kongruajn kun la nativa enirejo.

Por antaŭflanka kunlabora testado (ekz. `Captcha.hix`), rulu `bun dev` en `~/rs/any/webc`, kune kun `bun demo/cf/dev.js`, kiu defaŭlte aŭskultas sur haveno `18762`.

## Arkitekturo kaj reuzo

- Plurcelaj sondaj adaptaj bibliotekoj [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): enkapsulas la analizadon de `PG_URL` kaj `VK_URL` kaj la plur-nodan sondan logikon, kaj estas komune uzata de ĉi tiu ekzemplo kaj [demo/native](https://github.com/anydb-run/api/tree/main/demo/native)
- Enireja gluaĵo [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): dum modul-iniciato registras `@cf_sock.init_cf_sockets()`, `@demo_db.register()` kaj la rutadfabrikon, kaj eksportas `cf_on` kaj `http_start` al la gastiganto
- Enirejo de la soketa ponto [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): surbaze de pura HTTP-ponto, ĝi aldonas `cloudflare:sockets`, kaj [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) rekte antaŭenigas petojn al la pontotavolo
- Komunaj skriptoj kaj testaj helpiloj: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) respondecas pri kodado kaj malkodado de binaraj kadroj kaj pri analizado de funkcio-identigiloj, [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) kunmetas la funkciigan direktorion de `workerd`, [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) provizas lokan simuladan servon

## Rendimentaj kaj volumaj optimumigoj

- Enliniaj SIMD128-instrukcioj: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) aktivigas [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) por la celoj `wasm` kaj `wasm-gc`, kaj per `@simd` vektoraj instrukcioj akcelas la serĉadon de bajtoj en buferoj
- Unuigitaj optimumigaj antaŭagordoj: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) kaj [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) prizorgas la aron de ecoj subtenataj de Cloudflare Workers, kaj estas defaŭlte aktivigitaj per [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) kaj [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js)
- Kompromiso inter publikiga fortranĉado kaj deĉifrado: la Release-konstruado aktivigas `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` kaj `--strip-*` por forigi deĉifrajn sekciojn; la Debug-konstruado uzas `-O1 -g` por konservi deĉifrajn simbolojn, kaj la skripto subtenas superregon de la optimumiga nivelo per `--opt`
- Optimumigo de ĉenoj dum ligado: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) aktivigas `use-js-builtin-string` kaj `imported-string-constants`, kaj kun `wasm_esm_integration_builtins` reduktas la volumenon de la ĉenponto

## Konfiguraj klarigoj

- Nomo de la cel-Worker: eksportu `CF_NAME` en la loka `demo/cf/conf/cf/CF.js`, aŭ superregu ĝin per la mediovariablo `CF_WORKER_NAME`; se ĝi ne estas agordita, oni revenas al [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js)
- Interfaĉaj identigiloj: eksportu `CF_TOKEN` kaj `CF_ID` en `~/.config/token/cf.js`
- Detekto de datumbazo kaj bufermemoro: Agordu `PG_URL` kaj `VK_URL` en `demo/cf/conf/cf/env.js` aŭ per mediovariabloj; por pluraj egalrajtaj nodoj apartigu ilin per komoj. [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) ilin rekonos kiel `secret_text` por alŝuta ligado

```sh
# Ekzemplo de konektaĵo por pluraj nodoj
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## Rulado kaj deplojo

```sh
# Plenumu finfinan testadon, kiu kovras demo/native kaj demo/cf (kontrolu SIMD128, RPC, kaptĉifron kaj paneŝanĝon)
bun test ./demo/test.js

# Startigu la lokan workerd-evoluan servon (defaŭlte aŭskultas sur http://127.0.0.1:18762)
bun demo/cf/dev.js

# Kompilu la produktojn aparte kun la optimumigaj niveloj Debug kaj Release
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# Pakaĝu kaj optimumigu, alŝutu kaj deploju al Cloudflare Workers, kaj rulu la retan kontrolon
bun demo/cf/dist.js
```
