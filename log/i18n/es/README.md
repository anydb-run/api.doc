# log

Biblioteca de registro estructurado multiplataforma (compatible con `native`, `wasm`, `wasm-gc` y `js`), sin dependencias de paquetes internos, con los tiempos expresados uniformemente en milisegundos y con un decimal (como `ms=0.3`). Admite el filtrado por ámbito de módulo, eleva automáticamente a advertencias las solicitudes o consultas lentas y se integra perfectamente con HTTP, RPC de `hix`, PostgreSQL y Valkey.

## Características principales

- **Salida segura multiplataforma**: `native` y `js` envían la salida a la salida estándar por defecto, mientras que `wasm` y `wasm-gc` utilizan una implementación vacía por defecto (para evitar incorporar la importación de `spectest`); en Cloudflare Workers, [hio/cf](https://github.com/anydb-run/api/tree/main/hio/cf) vincula automáticamente `console.debug`, `log`, `warn` y `error` del entorno anfitrión.
- **Formato unificado de tiempos (ms, con un decimal)**: `@exec.now_us()` y `@log.us_to_ms(...)` permiten medir tiempos monótonos con precisión de microsegundos, que `@log.ms` y `format_ms` convierten de forma uniforme en valores en milisegundos con un decimal (como `ms=0.3` y `ms=12.0`).
- **Compatibilidad con dos formatos**: admite el formato `Text`, legible para las personas (`INFO  [http] method=GET path=/health status=200 ok=true ms=0.4`), y el formato `Json` de una sola línea (`{"ts":...,"level":"info","scope":"http",...,"ms":0.4}`).
- **Niveles por ámbito y umbrales de lentitud**: admite un `Level` global (`Debug` / `Info` / `Warn` / `Error` / `Off`), el control por ámbito mediante `set_scope_level` y la configuración mediante `set_slow_ms` o variables de entorno (`LOG_LEVEL`, `LOG_FORMAT`, `LOG_MAX_LEN`, `LOG_SLOW_MS`, `LOG_HTTP_SLOW_MS`, `LOG_RPC_SLOW_MS`, `LOG_PG_SLOW_MS`, `LOG_VK_SLOW_MS`).
- **Instrumentación automática de toda la cadena**:
  - **HTTP**: `@mw.TraceLog::with_log()` registra automáticamente en `[http]` el método de la solicitud (`GET`, `PUT`, `POST`, etc.), la ruta, la cadena de consulta, el código de estado, `ok`, la IP del cliente y el tiempo transcurrido `ms`.
  - **RPC de `hix`**: `@core.RpcConfig::default().with_log()`, junto con `hix/gen`, registra automáticamente en `[rpc]` el nombre de la función, el ID de llamada, los parámetros decodificados de la solicitud (`#derive(Debug)`), el estado de la respuesta y su código de estado, los errores de negocio, `ok` y el tiempo transcurrido `ms`.
  - **PostgreSQL**: `@pg` registra automáticamente en `[pg]` el nodo, el nombre de la base de datos, la sentencia SQL, la lista de parámetros, `ok`, los errores y el tiempo transcurrido `ms`.
  - **Valkey**: `@vk` registra automáticamente en `[vk]` el nodo, un resumen del comando o pipeline y los parámetros (ofuscando automáticamente las contraseñas de `AUTH` y `HELLO ... AUTH` como `"***"`), además de `ok`, los errores y el tiempo transcurrido `ms`.

## Inicio rápido

```moonbit
// Inicialización mediante código (el nivel predeterminado es Off para no afectar a las pruebas ni a las pruebas de rendimiento)
@log.setup(level=Info, format=Text)
@log.set_slow_ms("pg", 50.0)

// O inicialización mediante variables de entorno (por ejemplo, LOG_LEVEL=info LOG_FORMAT=json)
@log.init_from_env(key => @env.get_env_var(key))
@log.set_clock(@exec.now_ms)
```
