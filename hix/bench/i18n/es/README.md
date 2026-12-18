# hix/bench

Suite de microbenchmarks y pruebas de rendimiento de programación de extremo a extremo para el framework RPC `hix`, que abarca la codificación/decodificación del protocolo de línea, la codificación de Cookies y la distribución de solicitudes concurrentes en el servidor, y se compara con la implementación de referencia nativa en Rust de `hix`.

Los componentes principales se encuentran en [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) y [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie).

## Modo de ejecución

Ejecutar los benchmarks de release en entornos Native o Wasm-GC:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Ejecutar el conjunto completo de benchmarks en entornos Native, Wasm-GC y el grupo de control de Rust, y generar un resumen:

```bash
bun ./hix/bench/script/run.js
```

## Métricas evaluadas

- `frame_encode_16` / `frame_encode_into_16`: codificación independiente de tramas de respuesta por lotes y codificación reutilizando búferes
- `frame_decode_16` / `frame_decode_view_16`: decodificación completa de tramas de respuesta por lotes y recorrido mediante vistas sin copia de datos
- `call_li_roundtrip_8`: codificación/decodificación de `icode` para solicitudes por lotes de `CallLi` y validación de parámetros en ida y vuelta
- `b64url_roundtrip_64`: rendimiento de codificación/decodificación base64url para Cookies de dispositivo
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`: programación de extremo a extremo para una única llamada unaria, llamadas concurrentes por lotes y envío de flujos en el servidor
- `cookie_i_existing`: tiempo total del enlace RPC completo al montar el middleware `CookieI` y transportar una Cookie de dispositivo válida
