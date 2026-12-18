# demo/cf

[hix/core](https://github.com/anydb-run/api/tree/main/hix/core) põhinev näidisbackend, mis käitab Cloudflare Workers Wasm-GC keskkonnas binaarset RPC-d ja kinnituskoodi liidest ning tuvastab `cloudflare:sockets` kaudu PostgreSQL' ja Valkey sõlmi (staatilisi faile ei hostita).

Dünaamilised päringud suunatakse läbi mitte-JSPI tagasiside silla MoonBit'i korutiinidesse, et tagada algupärase sissepääsuga sarnane teeniseruteerimine ja mitme sõlme tõrkekorvamine.

Frontendi ühissuhtlemiseks (nt `Captcha.hix`) käivitage kataloogis `~/rs/any/webc` käsurida `bun dev` ja kasutage koos vaikimisi `18762` sadamas kuulatava rakendusega `bun demo/cf/dev.js`.

## Arhitektuur ja taaskasutus

- Sihtmärkidevaheline sondikogu [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): kapseldab `PG_URL` ja `VK_URL` lahendamise ning mitmesõlme tuvastamise loogika, mida kasutavad nii see näide kui ka [demo/native](https://github.com/anydb-run/api/tree/main/demo/native)
- Sissepääsu liimkood [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): mooduli initsialiseerimisel registreerib `@cf_sock.init_cf_sockets()`, `@demo_db.register()` ja routeerimistehase ning eksportib võõrustajale `cf_on` ja `http_start`
- Sillasisend [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): lisab puhtale HTTP-sillale `cloudflare:sockets`, ning [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) edastab päringud otse sillakihile.
- Ühisskriptid ja testimise abivahendid: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) vastutab binaarsete raamide kodeerimise ja dekodeerimise ning funktsioonide identifikaatorite lahendamise eest, [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) koostab `workerd` käivituskataloogi ning [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) pakub kohalikku simulatsiooniteenust

## Töötootluse ja mahu optimeerimine

- Inline SIMD128-instruktsioonid: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) aktiveerib `wasm` ja `wasm-gc` eesmärkidel [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm), kiirendades puhvri baitide hankimist `@simd` vektorinstruktsioonide abil
- Ühtlustatud optimeerimise eelseaded: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) ja [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) haldavad Cloudflare Workersi toetatud funktsioonide komplekti, mida [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) ja [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js) vaikimisi aktiveerivad
- Väljalaskmise kärpimine ja silumise tasakaal: Release-kokkupakkumine aktiveerib `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` ja `--strip-*` silumisandmete eemaldamiseks; Debug-kokkupakkumine kasutab `-O1 -g` silumissümboolide säilitamiseks, skript toetab optimeerimistaseme ületäitmist parameetriga `--opt`
- Lingimisejärgne stringide optimeerimine: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) aktiveerib `use-js-builtin-string` ja `imported-string-constants`, vähendades koos `wasm_esm_integration_builtins` stringide ühenduskihi mahtu

## Konfiguratsiooni juhised

- Siht-Workeri nimi: eksportige kohalikus failis `demo/cf/conf/cf/CF.js` muutuja `CF_NAME` või ületage see keskkonnamuutujaga `CF_WORKER_NAME`; kui konfigureerimata, kasutatakse vaikimisi faili [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js)
- Liidese tuvastusandmed: eksportige failis `~/.config/token/cf.js` muutujad `CF_TOKEN` ja `CF_ID`
- Andmebaasi ja vahemälu tuvastamine: määrake failis `demo/cf/conf/cf/env.js` või keskkonnamuutujates `PG_URL` ja `VK_URL`. Mitu samaväärset sõlme eraldage ingliskeelse komaga. [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) tuvastab need ja laeb üles sidumiseks `secret_text`-ina.

```sh
# Näide mitme sõlme ühendusstringist
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## Käivitamine ja kasutuselevõtt

```sh
# Käivitage lõpust lõpuni testid, mis katavad nii demo/native kui ka demo/cf (kontrollivad SIMD128-d, RPC-d, kinnituskoodi ja tõrkekorvamist)
bun test ./demo/test.js

# Käivitage kohalik workerd arendusteenus (kuulab vaikimisi aadressil http://127.0.0.1:18762)
bun demo/cf/dev.js

# Kompileerige ehitised eraldi Debug- ja Release-optimeerimistasemel
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# Pakendage optimeeritult, laadige üles ja võtke kasutusele Cloudflare Workersi ning käivitage liini kontroll
bun demo/cf/dist.js
```
