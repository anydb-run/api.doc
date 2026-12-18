# log

A cross-platform structured logging library (supporting `native`, `wasm`, `wasm-gc`, and `js`) with zero internal package dependencies. All durations are uniformly expressed in milliseconds with one decimal place (e.g., `ms=0.3`). It supports filtering by module scope, automatic escalation to warnings for slow requests/queries, and seamless integration with HTTP, `hix` RPC, PostgreSQL, and Valkey.

## Core Features

- **Cross-platform safe output**: `native`/`js` output to stdout by default, while `wasm`/`wasm-gc` default to a no-op implementation (avoiding the introduction of `spectest` imports); on Cloudflare Workers, the host `console.debug`/`log`/`warn`/`error` are automatically attached by [hio/cf](https://github.com/anydb-run/api/tree/main/hio/cf).
- **Unified duration format (ms, one decimal place)**: Microsecond-level monotonic durations are captured via `@exec.now_us()` and `@log.us_to_ms(...)`, then uniformly rendered by `@log.ms` and `format_ms` as millisecond values with one decimal place (e.g., `ms=0.3`, `ms=12.0`).
- **Dual format support**: Supports human-readable `Text` (`INFO  [http] method=GET path=/health status=200 ok=true ms=0.4`) and single-line `Json` (`{"ts":...,"level":"info","scope":"http",...,"ms":0.4}`).
- **Scope levels and slow thresholds**: Supports a global `Level` (`Debug` / `Info` / `Warn` / `Error` / `Off`), per-scope control via `set_scope_level`, and configuration via `set_slow_ms` or environment variables (`LOG_LEVEL`, `LOG_FORMAT`, `LOG_MAX_LEN`, `LOG_SLOW_MS`, `LOG_HTTP_SLOW_MS`, `LOG_RPC_SLOW_MS`, `LOG_PG_SLOW_MS`, `LOG_VK_SLOW_MS`).
- **Automatic end-to-end instrumentation**:
  - **HTTP**: `@mw.TraceLog::with_log()` automatically logs the `[http]` request method (`GET`/`PUT`/`POST`, etc.), path, query string, status code, `ok`, client IP, and duration `ms`.
  - **`hix` RPC**: `@core.RpcConfig::default().with_log()`, together with `hix/gen`, automatically logs the `[rpc]` function name, call ID, decoded request parameters (`#derive(Debug)`), response status and status code, business errors, `ok`, and duration `ms`.
  - **PostgreSQL**: `@pg` automatically logs the `[pg]` node, database name, SQL, parameter list, `ok`, errors, and duration `ms`.
  - **Valkey**: `@vk` automatically logs the `[vk]` node, command or pipeline summary, and parameters (passwords in `AUTH` and `HELLO ... AUTH` are automatically redacted as `"***"`), `ok`, errors, and duration `ms`.

## Quick Start

```moonbit
// Initialize in code (default level is Off to avoid affecting tests and benchmarks)
@log.setup(level=Info, format=Text)
@log.set_slow_ms("pg", 50.0)

// Or initialize from environment variables (e.g., LOG_LEVEL=info LOG_FORMAT=json)
@log.init_from_env(key => @env.get_env_var(key))
@log.set_clock(@exec.now_ms)
```
