# http/bench/tcp

Comparativa de rendiment del servidor TCP de bucle local HTTP/1.1: sota càrrega concurrent al mateix host, es compara el rendiment del servidor desenvolupat internament [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) amb el `moonbitlang/core/async/http` oficial.

Per a microproves de rendiment a nivell de memòria, vegeu [http/bench](https://github.com/anydb-run/api/tree/main/http/bench).

## Com executar-lo

Aquesta prova només admet l'objectiu Native; es pot executar directament o generar una comparativa de rendiment mitjançant l'script d'agregació:

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## Proves incloses

- `tcp_get_c1_300`: sol·licituds `GET /health` contínues a través d'una única connexió persistent
- `tcp_get_c16_1600`: sol·licituds `GET /health` mitjançant múltiples connexions persistents concurrents
- `tcp_put128_c16_1600`: sol·licituds d'eco `PUT /echo` amb una càrrega útil de 128 bytes, enviades a través de múltiples connexions persistents concurrents
