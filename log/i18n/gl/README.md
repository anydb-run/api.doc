# log

Biblioteca de rexistro estruturado multiplataforma (compatible con `native`, `wasm`, `wasm-gc`, `js`), cero dependencias de paquetes internos, tempos expresados de forma unificada en milisegundos e cun decimal (por exemplo, `ms=0.3`), filtrado por ámbito de módulo, escalado automático a alerta de peticións/consultas lentas e integración transparente con HTTP, RPC `hix`, PostgreSQL e Valkey.

## Características principais

- **Saída segura multiplataforma**: en `native`/`js` a saída predeterminada é a saída estándar; en `wasm`/`wasm-gc` a implementación predeterminada é baleira (para evitar introducir a importación `spectest`); en Cloudflare Workers, [hio/cf](https://github.com/anydb-run/api/tree/main/hio/cf) monta automaticamente `console.debug`/`log`/`warn`/`error` do hóspede.
- **Formato unificado de duración (ms, cun decimal)**: mediante `@exec.now_us()` e `@log.us_to_ms(...)` recóllese unha duración monótona en microsegundos, e `@log.ms` e `format_ms` represéntana de forma unificada como un valor en milisegundos cun decimal (por exemplo, `ms=0.3`, `ms=12.0`).
- **Compatibilidade con dous formatos**: admite `Text` lexible por persoas (`INFO  [http] method=GET path=/health status=200 ok=true ms=0.4`) e `Json` nunha soa liña (`{"ts":...,"level":"info","scope":"http",...,"ms":0.4}`).
- **Niveis por ámbito e limiares de lentitude**: admite `Level` global (`Debug` / `Info` / `Warn` / `Error` / `Off`), control por ámbito con `set_scope_level`, e configuración mediante `set_slow_ms` ou variables de contorno (`LOG_LEVEL`, `LOG_FORMAT`, `LOG_MAX_LEN`, `LOG_SLOW_MS`, `LOG_HTTP_SLOW_MS`, `LOG_RPC_SLOW_MS`, `LOG_PG_SLOW_MS`, `LOG_VK_SLOW_MS`).
- **Instrumentación automática en toda a cadea**:
  - **HTTP**: `@mw.TraceLog::with_log()` rexistra automaticamente o método da solicitude `[http]` (`GET`/`PUT`/`POST`, etc.), a ruta, a cadea de consulta, o código de estado, `ok`, o IP do cliente e o tempo empregado `ms`.
  - **RPC `hix`**: `@core.RpcConfig::default().with_log()` xunto con `hix/gen` rexistra automaticamente o nome da función `[rpc]`, o ID da chamada, os parámetros da solicitude descodificados (`#derive(Debug)`), o estado e o código de estado da resposta, os erros de negocio, `ok` e o tempo empregado `ms`.
  - **PostgreSQL**: `@pg` rexistra automaticamente o nodo `[pg]`, o nome da base de datos, SQL, a lista de parámetros, `ok`, os erros e o tempo empregado `ms`.
  - **Valkey**: `@vk` rexistra automaticamente o nodo `[vk]`, o resumo do comando ou da canalización, os parámetros (oculta automaticamente o contrasinal de `AUTH` e `HELLO ... AUTH` como `"***"`), `ok`, os erros e o tempo empregado `ms`.

## Inicio rápido

```moonbit
// Inicialización no código (o nivel predeterminado é Off, para evitar afectar ás probas e aos benchmarks)
@log.setup(level=Info, format=Text)
@log.set_slow_ms("pg", 50.0)

// Ou inicializar desde variables de contorno (por exemplo LOG_LEVEL=info LOG_FORMAT=json)
@log.init_from_env(key => @env.get_env_var(key))
@log.set_clock(@exec.now_ms)
```
