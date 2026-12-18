# http/bench/tcp

Benchmark for sammenligning av gjennomstrømning i HTTP/1.1-loopback-TCP-serverer. Under samtidig belastningstest på samme lokale loopback sammenlignes ytelsen til den egenutviklede [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) med den offisielle `moonbitlang/core/async/http`-serveren.

Mikrobenchmarks på minnenivå finnes i [http/bench](https://github.com/anydb-run/api/tree/main/http/bench).

## Kjøremåte

Dette benchmarket støtter kun Native-mål, og kan kjøres direkte eller via et samleskript som skriver ut en gjennomstrømningssammenligning:

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## Testpunkter

- `tcp_get_c1_300`: Enkel persistent tilkobling med kontinuerlige `GET /health`-forespørsler
- `tcp_get_c16_1600`: Flere samtidige, persistente tilkoblinger med `GET /health`-forespørsler
- `tcp_put128_c16_1600`: Flere samtidige, persistente tilkoblinger som sender `PUT /echo`-echo-forespørsler med 128 byte nyttelast
