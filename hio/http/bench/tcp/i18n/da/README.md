# http/bench/tcp

HTTP/1.1-gennemstrømningsbenchmark for loopback TCP-server. Sammenligner serverpræstation for den selvudviklede [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) med den officielle `moonbitlang/core/async/http`-server under samme lokale loopback-samtidige stress-test.

Mikrobemærk på hukommelsesniveau: se [http/bench](https://github.com/anydb-run/api/tree/main/http/bench).

## Kørsel

Denne benchmark understøtter kun Native-målet. Den kan køres direkte eller vises som gennemstrømningssammenligning via samlingsskriptet:

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## Testmål

- `tcp_get_c1_300`: kontinuerlige `GET /health`-forespørgsler på én permanent forbinding
- `tcp_get_c16_1600`: samtidige `GET /health`-forespørgsler på flere permanente forbindelser
- `tcp_put128_c16_1600`: samtidige `PUT /echo`-echos-forespørgsler med 128-bytes payload på flere permanente forbindelser
