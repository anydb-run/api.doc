# http/bench/tcp

Vergelijkende doorvoerbenchmark voor HTTP/1.1 TCP-servers op de loopback: onder identieke lokale concurrente belastingstoetsen wordt de zelfontwikkelde [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) vergeleken met de officiële `moonbitlang/core/async/http`-server op het gebied van doorvoerprestaties.

Voor geheugenniveau microbenchmarks, zie [http/bench](https://github.com/anydb-run/api/tree/main/http/bench).

## Uitvoeringswijze

Deze benchmark ondersteunt uitsluitend het Native-doel en kan rechtstreeks worden uitgevoerd of via een samenvattingscript de doorvergelijking weergeven:

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## Testprojecten

- `tcp_get_c1_300`: aaneengesloten `GET /health`-verzoeken via één persistente verbinding
- `tcp_get_c16_1600`: `GET /health`-verzoeken via meerdere gelijktijdige persistente verbindingen
- `tcp_put128_c16_1600`: `PUT /echo`-echoverzoeken met een payload van 128 bytes via meerdere gelijktijdige persistente verbindingen
