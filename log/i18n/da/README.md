# log

Plattformuafhængigt struktureret logbibliotek (understøtter `native`, `wasm`, `wasm-gc` og `js`), ingen interne pakkeafhængigheder, alle tidsforbrug opgøres konsekvent i millisekunder med ét decimaltal (f.eks. `ms=0.3`), understøtter filtrering efter modulområde samt automatisk opgradering af alarmer for langsomme anmodninger/forespørgsler og integreres problemfrit med HTTP, `hix` RPC, PostgreSQL og Valkey.

## Kernegenskaber

- **Plattformuafhængig sikker output**: `native`/`js` sender som standard output til standardoutput, mens `wasm`/`wasm-gc` som standard anvender en tom implementering (for at undgå import af `spectest`); under Cloudflare Workers monteres værtens `console.debug`/`log`/`warn`/`error` automatisk via [hio/cf](https://github.com/anydb-run/api/tree/main/hio/cf).
- **Konsistent tidsformat (ms, ét decimaltal)**: Ved hjælp af `@exec.now_us()` og `@log.us_to_ms(...)` indsamles monotont tidsforbrug på mikrosekundniveau, som derefter renderes konsekvent som millisekundværdier med ét decimaltal via `@log.ms` og `format_ms` (f.eks. `ms=0.3`, `ms=12.0`).
- **Understøttelse af to formater**: Understøtter både menneskelæselig `Text` (`INFO  [http] method=GET path=/health status=200 ok=true ms=0.4`) og enlinje-`Json` (`{"ts":...,"level":"info","scope":"http",...,"ms":0.4}`).
- **Niveauer for områder og tærskler for langsomhed**: Understøtter globalt `Level` (`Debug` / `Info` / `Warn` / `Error` / `Off`), områdestyret kontrol med `set_scope_level` samt konfiguration via `set_slow_ms` eller miljøvariabler (`LOG_LEVEL`, `LOG_FORMAT`, `LOG_MAX_LEN`, `LOG_SLOW_MS`, `LOG_HTTP_SLOW_MS`, `LOG_RPC_SLOW_MS`, `LOG_PG_SLOW_MS`, `LOG_VK_SLOW_MS`).
- **Automatisk sporing gennem hele kæden**:
  - **HTTP**: `@mw.TraceLog::with_log()` registrerer automatisk `[http]`-anmodningens metode (`GET`/`PUT`/`POST` osv.), sti, querystring, statuskode, `ok`, klient-IP og tidsforbrug `ms`.
  - **`hix` RPC**: `@core.RpcConfig::default().with_log()` registrerer i kombination med `hix/gen` automatisk `[rpc]`-funktionens navn, kaldes-ID, deserialiserede anmodningsparametre (`#derive(Debug)`), responsstatus og -kode, forretningsfejl, `ok` samt tidsforbrug `ms`.
  - **PostgreSQL**: `@pg` registrerer automatisk `[pg]`-node, databasenavn, SQL, parameterliste, `ok`, fejl og tidsforbrug `ms`.
  - **Valkey**: `@vk` registrerer automatisk `[vk]`-node, kommando eller pipelineoversigt, parametre (adgangskoder i `AUTH` og `HELLO ... AUTH` maskeres automatisk som `"***"`), `ok`, fejl og tidsforbrug `ms`.

## Hurtig start

```moonbit
// Initialisering af kode (standardniveau er Off for ikke at påvirke test og benchmarks)
@log.setup(level=Info, format=Text)
@log.set_slow_ms("pg", 50.0)

// Eller initialisering via miljøvariabler (f.eks. LOG_LEVEL=info LOG_FORMAT=json)
@log.init_from_env(key => @env.get_env_var(key))
@log.set_clock(@exec.now_ms)
```
