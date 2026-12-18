# log

Isang cross-platform na structured logging library (sumusuporta sa `native`, `wasm`, `wasm-gc`, at `js`), walang dependency sa internal package, pare-parehong nasa millisecond ang tagal at may isang decimal place (hal. `ms=0.3`), sumusuporta sa filtering ayon sa scope ng module, awtomatikong pagtataas ng antas ng alerto para sa mabagal na request/query, at seamless na integration sa HTTP, `hix` RPC, PostgreSQL, at Valkey.

## Mga pangunahing feature

- **Ligtas na output sa iba't ibang platform**: Ang `native`/`js` ay default na nag-o-output sa standard output, habang ang `wasm`/`wasm-gc` ay may default na empty implementation (upang maiwasan ang pag-import ng `spectest`); sa Cloudflare Workers, awtomatikong ini-mount ng [hio/cf](https://github.com/anydb-run/api/tree/main/hio/cf) ang `console.debug`/`log`/`warn`/`error` ng host.
- **Pinag-isang format ng tagal (ms, may isang decimal place)**: Sa tulong ng `@exec.now_us()` at `@log.us_to_ms(...)`, kinokolekta ang microsecond-level na monotonic timing; pagkatapos ay pinag-iisang ni-rerender ito ng `@log.ms` at `format_ms` bilang millisecond value na may isang decimal place (hal. `ms=0.3`, `ms=12.0`).
- **Suporta sa dalawang format**: Sumusuporta sa `Text` na nababasa ng tao (`INFO  [http] method=GET path=/health status=200 ok=true ms=0.4`) at single-line na `Json` (`{"ts":...,"level":"info","scope":"http",...,"ms":0.4}`).
- **Antas ng scope at slow threshold**: Sumusuporta sa global na `Level` (`Debug` / `Info` / `Warn` / `Error` / `Off`), kontrol bawat scope gamit ang `set_scope_level`, at configuration gamit ang `set_slow_ms` o environment variable (`LOG_LEVEL`, `LOG_FORMAT`, `LOG_MAX_LEN`, `LOG_SLOW_MS`, `LOG_HTTP_SLOW_MS`, `LOG_RPC_SLOW_MS`, `LOG_PG_SLOW_MS`, `LOG_VK_SLOW_MS`).
- **Awtomatikong instrumentation sa buong chain**:
  - **HTTP**: Awtomatikong itinatala ng `@mw.TraceLog::with_log()` ang `[http]` request method (`GET`/`PUT`/`POST`, atbp.), path, query string, status code, `ok`, client IP, at tagal na `ms`.
  - **`hix` RPC**: Gamit ang `@core.RpcConfig::default().with_log()` kasama ang `hix/gen`, awtomatikong itinatala ang `[rpc]` function name, call ID, na-decode na request parameter (`#derive(Debug)`), status at status code ng response, business error, `ok`, at tagal na `ms`.
  - **PostgreSQL**: Awtomatikong itinatala ng `@pg` ang `[pg]` node, pangalan ng database, SQL, listahan ng parameter, `ok`, error, at tagal na `ms`.
  - **Valkey**: Awtomatikong itinatala ng `@vk` ang `[vk]` node, buod ng command o pipeline, mga parameter (awtomatikong mine-mask ang password sa `AUTH` at `HELLO ... AUTH` bilang `"***"`), `ok`, error, at tagal na `ms`.

## Mabilis na pagsisimula

```moonbit
// Inisyalisasyon sa code (Off ang default na level upang hindi maapektuhan ang mga test at benchmark)
@log.setup(level=Info, format=Text)
@log.set_slow_ms("pg", 50.0)

// O i-initialize mula sa mga environment variable (hal. LOG_LEVEL=info LOG_FORMAT=json)
@log.init_from_env(key => @env.get_env_var(key))
@log.set_clock(@exec.now_ms)
```
