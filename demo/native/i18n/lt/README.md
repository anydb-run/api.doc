# demo/native

Pavyzdinės programos natyviojo HTTP galinio serverio įėjimas, teikiantis binarinių RPC sąsajų maršrutizavimą, patikros kodų galinę sąsają ir natyviojo proceso administravimo parametrų palaikymą (statiniai failai neparodomi).

Paslauga paleidimo metu iškviesta [demo/db](https://atomgit.com/anydb/api/tree/main/demo/db) registravo patikros kabliuką, taip natyviojoje aplinkoje vykdydama tokį patį PostgreSQL ir Valkey neveikimo perkėlimo patikrinimo algoritmą kaip [demo/cf](https://atomgit.com/anydb/api/tree/main/demo/cf).

Atliekant priekinio serverio bendrą derinimą (pvz., `Captcha.hix`), `~/rs/any/webc` kataloge paleiskite `bun dev` ir naudokite jį kartu su šiuo galiniu serveriu, numatytuoju būdu klausančiu `18762` uosto.

## Konfigūracijos parametrai

Klausymo adresą ir galinio serverio jungimosi tašką valdykite aplinkos kintamaisiais:

- `HOST` ir `PORT`: klausymo hostas ir uostas, numatytieji – `127.0.0.1` ir `18762`

- `PG_URL` ir `VK_URL`: neprivalomi PostgreSQL / Valkey jungties nurodymai, palaikantys kelis lygiaverčių mazgų adresus, atskirtus kableliais

- `REUSE_PORT` ir `PIN_CPU`: uosto pakartotinio naudojimo jungiklis ir priskirto CPU branduolio numeris

- `CTRL_UDS` ir `READY_FILE`: kontrolės soketo kelias ir pasirengimo pranešimo failas, skirtas testavimo scenarijams sinchroniškai laukti paslaugos paleidimo

## Kompiliavimas ir testavimas

```sh
# Sukompiliuokite ir paleiskite natyvųjį galinį serverį (numatytuoju būdu klausys http://127.0.0.1:18762)
moon run --target native demo/native

# Kompleksinių demo/native ir demo/cf end-to-end testų paleidimas
bun test ./demo/test.js
```
