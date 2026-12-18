# http/bench/tcp

Benchmark comparativo do caudal dun servidor TCP de bucle HTTP/1.1, que compara o rendemento do lado do servidor de [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) (desenvolvemento interno) co do `moonbitlang/core/async/http` oficial nunha proba de presión concurrente no bucle local do mesmo equipo.

Para as microprobas a nivel de memoria, ver [http/bench](https://github.com/anydb-run/api/tree/main/http/bench).

## Modo de execución

Este benchmark so admite o obxectivo Native e pódese executar directamente ou a través dun guión de resumo para obter o comparativo de caudal:

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## Probas de avaliación

- `tcp_get_c1_300`: solicitudes continuas de `GET /health` nunha única conexión persistente
- `tcp_get_c16_1600`: solicitudes de `GET /health` en múltiples conexións persistentes concurrentes
- `tcp_put128_c16_1600`: solicitudes de eco `PUT /echo` cunha carga de 128 bytes en múltiples conexións persistentes concurrentes
