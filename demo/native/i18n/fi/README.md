# demo/native

Esimerkkisovelluksen natiivin HTTP-takapään päätepiste, joka tarjoaa binäärisen RPC-liittymän reitityksen, vahvistuskoodipäätepisteen ja natiiviprosessin ylläpitoparametrien tuen (ei statisten tiedostojen palvelua).

Palvelu rekisteröi käynnistyksessä [demo/db](https://atomgit.com/anydb/api/tree/main/demo/db) -moduulin kautta vikasietoisuustarkistuskoukut, jolloin natiiviympäristössä suoritetaan [demo/cf](https://atomgit.com/anydb/api/tree/main/demo/cf) -moduulin kanssa sama PostgreSQLin ja Valkeyn vikasietoisuustarkistuslogiikka.

Etupään yhdessä testauksessa (esim. `Captcha.hix`) suorita `bun dev` hakemistossa `~/rs/any/webc` ja käytä yhdessä tämän takapalvelimen kanssa, joka kuuntelee oletusarvoisesti portissa `18762`.

## Asetukset

Ympäristömuuttujilla ohjataan kuunteluosoitetta ja takapään yhteyskohdetta:

- `HOST` ja `PORT`: kuuntelun host ja portti, oletusarvot `127.0.0.1` ja `18762`

- `PG_URL` ja `VK_URL`: valinnaiset PostgreSQLin / Valkeyn yhteysmerkkijonot; useat vertaissolmut voi erottaa pilkuilla

- `REUSE_PORT` ja `PIN_CPU`: portin uudelleenkäyttökytkin sekä CPU-siiman kiinnitystunnus

- `CTRL_UDS` ja `READY_FILE`: hallintasoletin polku ja valmiusportin ilmoitustiedosto, joilla testiskriptit synkronoivat palvelun käynnistymisen odottamisen

## Kokoaminen ja testaus

```sh
# Käännä ja käynnistä natiivi takapalvelin (kuuntelee oletusarvoisesti osoitteessa http://127.0.0.1:18762)
moon run --target native demo/native

# Suorita demo/native- ja demo/cf-moduulit kattava päästä päähän -testi
bun test ./demo/test.js
```
