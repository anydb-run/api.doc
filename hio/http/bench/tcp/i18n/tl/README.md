# http/bench/tcp

Baseline ng paghahambing ng throughput sa HTTP/1.1 loopback TCP server: sa ilalim ng sabay-sabay na load test sa local loopback, inihahambing ang performance ng sariling binuong [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) at ng opisyal na `moonbitlang/core/async/http` server.

Para sa memory-level microbenchmark, tingnan ang [http/bench](https://github.com/anydb-run/api/tree/main/http/bench).

## Paraan ng pagpapatakbo

Sinusuportahan lamang ng baseline na ito ang Native target; maaari itong direktang patakbuhin o gamitin ang summary script para ilabas ang paghahambing ng throughput:

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## Mga sinusukat na item

- `tcp_get_c1_300`: sunud-sunod na `GET /health` request sa iisang persistent connection
- `tcp_get_c16_1600`: sabay-sabay na `GET /health` request mula sa maraming persistent connection
- `tcp_put128_c16_1600`: sabay-sabay na `PUT /echo` echo request na may 128-byte payload mula sa maraming persistent connection
