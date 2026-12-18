# http/bench/tcp

Test bazë krahasues i prodhueshmërisë së serverit TCP loopback HTTP/1.1, i cili krahason performancën e serverit të zhvilluar brenda [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) me atë zyrtar `moonbitlang/core/async/http` nën test ngarkese konkurrente lokale të njëjta.

Testet mikrobazë në nivel memorie shihni në [http/bench](https://github.com/anydb-run/api/tree/main/http/bench).

## Mënyra e ekzekutimit

Ky test bazë mbështet vetëm objektivin Native dhe mund të ekzekutohet drejtpërdrejt ose përmes skriptit të mbledhjes për të nxjerrë krahasimin e prodhueshmërisë:

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## Projektet e vlerësimit

- `tcp_get_c1_300`: Kërkesa të vazhdueshme `GET /health` përmes një lidhjeje të vetme të qëndrueshme
- `tcp_get_c16_1600`: Kërkesa `GET /health` përmes shumë lidhjesh të qëndrueshme në paralel
- `tcp_put128_c16_1600`: Kërkesa `PUT /echo` për reflektim me ngarkesë prej 128 bajtesh, përmes shumë lidhjesh të qëndrueshme në paralel
