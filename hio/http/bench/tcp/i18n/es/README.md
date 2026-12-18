# http/bench/tcp

Comparativa de rendimiento de un servidor TCP de bucle local HTTP/1.1: bajo pruebas de estrés concurrentes en el mismo bucle local, se comparan los rendimientos del servidor desarrollado internamente [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) y del servidor oficial `moonbitlang/core/async/http`.

Para micropruebas de referencia a nivel de memoria, consulte [http/bench](https://github.com/anydb-run/api/tree/main/http/bench).

## Modo de ejecución

Esta prueba de referencia solo es compatible con el objetivo Native. Puede ejecutarse directamente o generar una comparativa de rendimiento mediante el script de agregación:

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## Casos evaluados

- `tcp_get_c1_300`: solicitudes continuas de `GET /health` a través de una única conexión persistente
- `tcp_get_c16_1600`: solicitudes de `GET /health` a través de múltiples conexiones persistentes concurrentes
- `tcp_put128_c16_1600`: solicitudes de eco `PUT /echo` con una carga útil de 128 bytes a través de múltiples conexiones persistentes concurrentes
