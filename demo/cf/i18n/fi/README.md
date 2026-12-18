# demo/cf

Taustajärjestelmän esimerkki [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) -pohjalta, joka ajaa binääri-RPC- ja CAPTCHA-rajapinnat Cloudflare Workersin Wasm-GC-ympäristössä ja kartoittaa PostgreSQL- ja Valkey-solmut `cloudflare:sockets`-liittymän kautta (ei tarjoile staattisia tiedostoja).

Dynaamiset pyynnöt ohjataan ei-JSPI-palautuskutsusillan kautta MoonBit-korootteille, jolloin liiketoiminnallinen reititys ja monisolmuinen vianjakselu vastaavat natiivia tulospistettä.

Etupään yhteistoimintatarkistuksen (esim. `Captcha.hix`) suorittamiseksi aja `bun dev` hakemistossa `~/rs/any/webc` yhdessä `bun demo/cf/dev.js`-käskyn kanssa, joka kuuntelee oletusporttia `18762`.

## Arkkitehtuuri ja uudelleenkäyttö

- Monikohdetunnistuskirjasto [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): kapseloi `PG_URL`- ja `VK_URL`-osoitteiden käsittelyn sekä monisolmujen tunnistuslogiikan, ja sitä käyttävät sekä tämä esimerkki että [demo/native](https://github.com/anydb-run/api/tree/main/demo/native)
- Käynnistysliimakohta [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): rekisteröi moduulin alustuksessa `@cf_sock.init_cf_sockets()`- ja `@demo_db.register()`-toiminnot sekä reititysfabrikon ja tuottaa isännälle `cf_on`- ja `http_start`-toiminnot
- Soketinsillan tulospiste [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): asettaa `cloudflare:sockets` pelkän HTTP-sillan päälle, ja [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) ohjaa pyynnöt suoraan silta-kerrokseen
- Yhteiset skriptit ja testiapurit: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) vastaa binääri­kehysten koodauksesta ja dekoodauksesta sekä toimintotunnisteiden käsittelystä, [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) kokoaa `workerd`-ajohakemiston ja [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) tarjoaa paikallisen simulointipalvelun

## Suorituskyky- ja kokoonoptimointi

- Sisällytetyt SIMD128-ohjeet: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) ottaa `wasm`- ja `wasm-gc`-kohteissa käyttöön [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) -moduulin ja nopeuttaa puskuri­tavujen hakemista `@simd`-vektoriohjeiden avulla
- Yhdistetty optimointi­esiasetus: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) ja [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) ylläpitävät Cloudflare Workersin tukemia ominaisuuksia, ja [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) sekä [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js) ottavat ne oletusarvoisesti käyttöön
- Julkaisun karsimisen ja vianmäärityksen tasapaino: Release-koonnissa käytetään `--closed-world`-, `--type-finalizing`-, `--type-merging`-, `--optimize-casts`-, `--gufa-optimizing`-, `-Oz`- ja `--strip-*`-valintoja vianmääritysosien poistoon; Debug-koonnissa `-O1 -g` säilyttää vianmäärityssymbolit, ja skripti tukee optimointitason korvaamista parametrilla `--opt`
- Linkkaus­aikainen merkkijono­optimointi: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) ottaa käyttöön `use-js-builtin-string`- ja `imported-string-constants`-asetukset, ja yhdessä `wasm_esm_integration_builtins`-moduulin kanssa pienentää merkkijono­sillan kokoa

## Konfiguraatio­ohjeet

- Kohde­Workerin nimi: määritetään paikallisessa tiedostossa `demo/cf/conf/cf/CF.js` muuttujalla `CF_NAME` tai korvataan ympäristömuuttujalla `CF_WORKER_NAME`; jos sitä ei ole määritetty, palautetaan [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js) -tiedostoon
- Rajapinnan tunnukset: määritetään tiedostossa `~/.config/token/cf.js` muuttujilla `CF_TOKEN` ja `CF_ID`
- Tietokannan ja välimuistin tunnistus: Aseta `PG_URL` ja `VK_URL` joko tiedostossa `demo/cf/conf/cf/env.js` tai ympäristömuuttujiin. Useat tasavertaiset solmut erotetaan englanninkielisillä pilkuilla. [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) tunnistaa ne ja ladataan ne `secret_text`-sidoimina

```sh
# Esimerkki usean solmun yhteysmerkkijonosta
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## Käyttö ja käyttöönotto

```sh
# Suorita päästä päähän -testaukset, jotka kattavat demo/native- ja demo/cf-osuudet (validoi SIMD128, RPC, CAPTCHA ja vianjakselu)
bun test ./demo/test.js

# Käynnistä paikallinen workerd-kehityspalvelu (kuuntelee oletuksena http://127.0.0.1:18762)
bun demo/cf/dev.js

# Käännä tuotokset erikseen Debug- ja Release-optimointitasoilla
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# Pakkaa, optimoi, lataa ja ota käyttöön Cloudflare Workersissa sekä suorita verkkotarkistus
bun demo/cf/dist.js
```
