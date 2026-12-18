# http/bench/tcp

HTTP/1.1 loopback TCP server throughput benchmark comparing the server performance of the custom [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) implementation with the official `moonbitlang/core/async/http` implementation under concurrent load testing on the same machine's loopback interface.

For memory-level microbenchmarks, see [http/bench](https://github.com/anydb-run/api/tree/main/http/bench).

## How to Run

This benchmark supports only the Native target. You can run it directly or use the summary script to output the throughput comparison:

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## Benchmark Cases

- `tcp_get_c1_300`: Consecutive `GET /health` requests over a single persistent connection
- `tcp_get_c16_1600`: `GET /health` requests over multiple concurrent persistent connections
- `tcp_put128_c16_1600`: `PUT /echo` requests with 128-byte payloads sent over multiple concurrent persistent connections
