# demo/native

Ingangspunt van de native HTTP-backend van de voorbeeldapplicatie, met routing voor binaire RPC-interfaces, een captcha-eindpunt en ondersteuning voor operationele parameters van het native proces (geen hosting van statische bestanden).

Bij opstarten roept de service [demo/db](https://atomgit.com/anydb/api/tree/main/demo/db) aan om detectiehooks te registreren, waardoor in de native omgeving dezelfde PostgreSQL- en Valkey-failoverdetectielogica wordt uitgevoerd als in [demo/cf](https://atomgit.com/anydb/api/tree/main/demo/cf).

Voor front-endintegratie (bv. `Captcha.hix`) voert u in `~/rs/any/webc` de opdracht `bun dev` uit, in combinatie met deze backenddienst die standaard luistert op poort `18762`.

## Configuratie-opties

Het luisteradres en het backendverbindingstarget worden ingesteld via omgevingsvariabelen:

- `HOST` en `PORT`: luisterhost en -poort, standaard `127.0.0.1` en `18762`

- `PG_URL` en `VK_URL`: optionele verbindingsstrings voor PostgreSQL / Valkey, met ondersteuning voor meerdere peer-nodeadressen gescheiden door komma's

- `REUSE_PORT` en `PIN_CPU`: schakelaar voor poorthergebruik en CPU-kernnummer voor binding

- `CTRL_UDS` en `READY_FILE`: het pad voor de control-socket en het gereedheidsnotificatiebestand, zodat testscripts synchroon kunnen wachten tot de service is opgestart

## Compileren en testen

```sh
# Compileer en start de native backend (standaard luistert op http://127.0.0.1:18762)
moon run --target native demo/native

# Voer de end-to-endtests uit die demo/native en demo/cf dekken
bun test ./demo/test.js
```
