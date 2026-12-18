# demo/native

Inngangen til den native HTTP-backenden i eksempelapplikasjonen, som tilbyr ruting for binære RPC-grensesnitt, CAPTCHA-endepunkt og støtte for driftsparametrar for den native prosessen (hostar ikkje statiske filer).

Ved oppstart kallar tenesta [demo/db](https://atomgit.com/anydb/api/tree/main/demo/db) for å registrere ein deteksjonshake, og køyrer dermed i det opphavlege miljøet same feilbytingsdeteksjonslogikk for PostgreSQL og Valkey som i [demo/cf](https://atomgit.com/anydb/api/tree/main/demo/cf).

Ved frontend-samsysteming (til dømes `Captcha.hix`) køyrer du `bun dev` i `~/rs/any/webc`, i kombinasjon med denne backend-tenesta som standard lyttar på port `18762`.

## Konfigurasjonsalternativ

Kontroller lytteadresse og backend-tilkoplingsmål med miljøvariablar:

- `HOST` og `PORT`: vert og port for lytting, standard `127.0.0.1` og `18762`

- `PG_URL` og `VK_URL`: Valfrie tilkoplingsstrengar for PostgreSQL / Valkey, med støtt for fleire likeverdige nodeadresser skilte med komma

- `REUSE_PORT` og `PIN_CPU`: Brytar for portgjenbruk og nummer på CPU-kjernen tenesta skal bindast til

- `CTRL_UDS` og `READY_FILE`: Styringssocketsøkjebane og fil for varsel om klar port, slik testskript kan vente synkront på at tenesta startar

## Bygg og test

```sh
# Kompiler og start den native backenden (lyttar standard på http://127.0.0.1:18762)
moon run --target native demo/native

# Køyre ende-til-ende-testar som dekkjer demo/native og demo/cf
bun test ./demo/test.js
```
