# hix/bench

`hix`-RPC-kehyksen mikro-vertailutestit ja päästä päähän ajoituksen suorituskykytestisarja, jotka kattavat linjaprotokollan koodauksen ja dekoodauksen, Cookie-koodauksen sekä palvelimen rinnakkaispyyntöjen jakelun; vertailu tehdään Rustin natiivia `hix`-referenssiimplementaatiota vasten.

Keskeiset komponentit löytyvät osoitteista [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) ja [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie).

## Käynnistäminen

Suorita julkaisutason vertailutestit Native- tai Wasm-GC-ympäristössä:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Suorita Native-, Wasm-GC- ja Rustin verrokkiryhmän koko vertailutestisarja ja tulosta yhteenveto:

```bash
bun ./hix/bench/script/run.js
```

## Arviointikohteet

- `frame_encode_16` / `frame_encode_into_16`: vastausruiden erillinen eräkohtainen koodaus ja puskurin uudelleenkäyttöön perustuva koodaus
- `frame_decode_16` / `frame_decode_view_16`: vastausruiden täysi eräkohtainen dekoodaus ja nollakopiointinäkymän läpikäynti
- `call_li_roundtrip_8`: `CallLi`-eräpyyntöjen `icode`-koodaus ja -dekoodaus sekä parametrien tarkistuksen meno-paluu
- `b64url_roundtrip_64`: laitteen Cookie-tietojen base64url-koodauksen ja -dekoodauksen läpäisykyky
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`: yhden yksittäisen RPC-kutsun, rinnakkaisen eräkutsun sekä palvelimen suoratoistolähetyksen päästä päähän ajoitus
- `cookie_i_existing`: `CookieI`-välitysohjelmiston liittäminen ja voimassa olevan laitteen Cookie-tietojen mukana kulkevan täydellisen RPC-yhteyksen kesto
