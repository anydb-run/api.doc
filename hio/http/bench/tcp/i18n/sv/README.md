# http/bench/tcp

HTTP/1.1-loopback TCP-server – genomströmningsjämförelsebenchmark. Under samma lokala loopback-parallellellastningstest jämförs serverprestandan för den egenutvecklade [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) med den officiella `moonbitlang/core/async/http`.

Se [http/bench](https://github.com/anydb-run/api/tree/main/http/bench) för mikrobenchmarkar på minnesnivå.

## Körning

Denna benchmark stöder endast Native-mål och kan köras direkt eller via ett sammanställningsskript för att visa genomströmningsjämförelse:

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## Benchmarkobjekt

- `tcp_get_c1_300`: En enda persistent anslutning skickar upprepade `GET /health`-förfrågningar
- `tcp_get_c16_1600`: Flera parallella persistenta anslutningar skickar `GET /health`-förfrågningar
- `tcp_put128_c16_1600`: Flera parallella persistenta anslutningar skickar `PUT /echo`-återkopplingsförfrågningar med en nyttolast på 128 byte
