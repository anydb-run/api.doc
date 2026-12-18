# demo/cf

Primer zadnjega dela, ki na podlagi [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) v okolju Cloudflare Workers Wasm-GC izvaja binarni RPC in vmesnike za preverjanje kode, ter prek `cloudflare:sockets` zaznava vozlišča PostgreSQL in Valkey (ne gosti statičnih datotek).

Dinamični zahtevki prek mostu s povratnimi klici (ne JSPI) vstopijo v korutine MoonBit in zagotovijo enako poslovno usmerjanje kot izvorni vhod ter preklop med več vozlišči ob okvari.

Za skupno testiranje sprednjega dela (npr. `Captcha.hix`) v `~/rs/any/webc` zaženite `bun dev` in ga uporabljajte skupaj s privzetim `bun demo/cf/dev.js`, ki prisluškuje na vratih `18762`.

## Arhitektura in ponovna uporaba

- Prilagoditvena knjižnica za medciljno raziskovanje [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): enkapsulira razlago `PG_URL` in `VK_URL` ter logiko raziskovanja več nodov, skupno uporabljajo jo ta primer in [demo/native](https://github.com/anydb-run/api/tree/main/demo/native)
- Vstopni lepljivi kod [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): ob inicializaciji modula registrira `@cf_sock.init_cf_sockets()`, `@demo_db.register()` in tovaro usmerjanja ter gostu izvozi `cf_on` in `http_start`
- Vhod za mostovanje vtičnic [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): na podlagi mostu, ki uporablja zgolj HTTP, doda `cloudflare:sockets`, zahtevke pa neposredno preusmeri [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) v plast mostu
- Splošne skripte in testi: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) je odgovoren za kodiranje in odkodiranje binarnih ogrodij ter razlago identifikatorjev funkcij, [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) sestavi delovni imenik za `workerd`, [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) pa zagotavlja lokalno simulacijo storitve

## Optimizacija zmogljivosti in velikosti

- Vključena (inlinirana) navodila SIMD128: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) omogoči [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) za cilji `wasm` in `wasm-gc`, s pomočjo vektorskih navodil `@simd` pa pospeši iskanje bajtov v medpomnilniku
- Enotni optimizacijski prednastavitve: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) in [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) vzdržujejo nabor lastnosti, ki jih podpira Cloudflare Workers, privzeto omogočijo pa jih [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) in [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js)
- Uravnoteženje med izdajno odrezavo in razhroščevanjem: Release gradnja omogoči `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` ter `--strip-*` za odstranjevanje razhroščevalnih odsekov; Debug gradnja uporablja `-O1 -g` za ohranjanje razhroščevalnih simbolov, skripte pa podpirajo `--opt` za prepis stopnje optimizacije
- Optimizacija nizov ob povezovanju: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) omogoči `use-js-builtin-string` in `imported-string-constants`, skupaj z `wasm_esm_integration_builtins` pa zmanjša velikost mostu za nize

## Navodila za konfiguracijo

- Ime ciljnega delavca (Worker): v lokalnem `demo/cf/conf/cf/CF.js` izvozite `CF_NAME` ali ga prepisite s spremenljivko okolja `CF_WORKER_NAME`; če ni konfigurirano, se uporabi privzeta vrednost iz [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js)
- Vmesniški poverilni podatki: v `~/.config/token/cf.js` izvozite `CF_TOKEN` in `CF_ID`
- Preverjanje podatkovne zbirke in predpomnilnika: v `demo/cf/conf/cf/env.js` ali prek okoljskih spremenljivk nastavite `PG_URL` in `VK_URL`; več enakovrednih vozlišč ločite z angleškimi vejicami, [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) pa jih bo prepoznal kot `secret_text` in jih naložil ter vezal

```sh
# Primer povezav za več vozlišč
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## Zagon in uvedba

```sh
# Izvedite celovite teste od konca do konca, ki pokrivajo demo/native in demo/cf (preverjajo SIMD128, RPC, preverjanje kode in preklop ob okvari)
bun test ./demo/test.js

# Zaženite lokalni razvojni strežnik workerd (privzeto prisluškuje na http://127.0.0.1:18762)
bun demo/cf/dev.js

# Proizvode prevedite ločeno z optimizacijskima ravnema Debug in Release
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# Paket optimizirajte, naložite in uvedite v storitev Cloudflare Workers ter izvedite preverjanje v živo
bun demo/cf/dist.js
```
