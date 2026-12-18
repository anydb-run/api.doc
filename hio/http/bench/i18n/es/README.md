# http/bench

Suite de microbenchmarks para componentes básicos del protocolo HTTP, canalizaciones de middleware y servicios de pipelining HTTP/1.1, que mide el tiempo de análisis de encabezados de solicitud, distribución de rutas y procesamiento de conexiones de canalización en memoria.

Cubre [http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) y [http/h1](https://github.com/anydb-run/api/tree/main/http/h1); para la comparación real con TCP de bucle, véase [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp).

## Modo de ejecución

Ejecutar microbenchmarks de HTTP a nivel de memoria en Native o Wasm-GC:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Ejecutar con un solo comando los microbenchmarks de Native y Wasm-GC junto con la prueba comparativa de TCP de bucle:

```bash
bun ./http/bench/script/run.js
```

## Elementos evaluados

- `headers_get_set_64`: operaciones de consulta, establecimiento y eliminación en `Headers` sin distinción entre mayúsculas y minúsculas
- `cookie_get_multi_64`: extracción de un campo específico desde un encabezado `Cookie` con múltiples pares clave-valor mediante `@base.cookie_get`
- `router_mw_put_16`: distribución de la ruta `PUT` a través de la pila de middlewares `Cors`, `RealIp` y `TraceLog` en `Router`
- `h1_pipe_get_20` / `h1_pipe_put_10`: procesamiento de solicitudes `GET` y `PUT` en pipelining HTTP/1.1 sobre una canalización en memoria mediante `@h1.serve_conn`
