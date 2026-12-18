# demo/native

Die oorspronklike HTTP-agterkant-insetpunt van die voorbeeldtoepassing, wat binêre RPC-koppelvlakroetes, 'n verifikasiekode-eindpunt en ondersteuning vir oorspronklike prosesbedryfsparameters bied (geen statiese lêers word gehos nie).

Die diens roep by opstart [demo/db](https://atomgit.com/anydb/api/tree/main/demo/db) aan om opsporingshaakies te registreer, sodat dieselfde PostgreSQL- en Valkey-foutoorskakel-opsporingslogika as [demo/cf](https://atomgit.com/anydb/api/tree/main/demo/cf) in die oorspronklike omgewing uitgevoer word.

Vir voorfront-integrasietoetse (bv. `Captcha.hix`), voer `bun dev` in `~/rs/any/webc` uit, saam met hierdie agterkantdien wat standaard op poort `18762` luister.

## Konfigurasieitems

Beheer die luisteradres en die agterkantverbindingsdoelwit deur omgewingsvariabels:

- `HOST` en `PORT`: die luistergasheer en -poort, standaard `127.0.0.1` en `18762`

- `PG_URL` en `VK_URL`: opsionele PostgreSQL- / Valkey-verbindingstekstreë; verskeie gelykwaardige knooppunte wat deur komma's geskei word, word ondersteun

- `REUSE_PORT` en `PIN_CPU`: skakelaar vir poorthergebruik en CPU-kernbindingsnommer

- `CTRL_UDS` en `READY_FILE`: pad vir die beheersoket en die gereedheidskennisgewingslêer, sodat toetskrifte gelyktydig kan wag vir die diens se opstart

## Bou en toets

```sh
# Kompileer en begin die oorspronklike agterkant (luister standaard na http://127.0.0.1:18762)
moon run --target native demo/native

# Voer die eind-tot-eind-toetse uit wat demo/native en demo/cf dek
bun test ./demo/test.js
```
