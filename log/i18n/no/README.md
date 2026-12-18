# log

Et plattformuavhengig bibliotek for strukturert logging (med støtte for `native`, `wasm`, `wasm-gc` og `js`), uten interne pakkeavhengigheter. All tidsbruk angis i millisekunder med én desimal (f.eks. `ms=0.3`). Støtter filtrering etter modulomfang, automatisk oppgradering til advarsler ved trege forespørsler/spørringer og sømløs integrasjon med HTTP, `hix` RPC, PostgreSQL og Valkey.

## Kjernefunksjoner

- **Sikker utskrift på tvers av plattformer**: `native`/`js` skriver som standard til standardutdata, mens `wasm`/`wasm-gc` som standard bruker en tom implementasjon (for å unngå import av `spectest`). I Cloudflare Workers kobler [hio/cf](https://github.com/anydb-run/api/tree/main/hio/cf) automatisk til vertens `console.debug`/`log`/`warn`/`error`.
- **Enhetlig format for tidsbruk (ms, med én desimal)**: `@exec.now_us()` og `@log.us_to_ms(...)` brukes til å måle monoton tidsbruk med mikrosekundoppløsning, mens `@log.ms` og `format_ms` sørger for at verdien alltid gjengis i millisekunder med én desimal (f.eks. `ms=0.3` og `ms=12.0`).
- **Støtte for to formater**: Støtter både `Text`, som er lett lesbart for mennesker (`INFO  [http] method=GET path=/health status=200 ok=true ms=0.4`), og `Json` på én linje (`{"ts":...,"level":"info","scope":"http",...,"ms":0.4}`).
- **Nivåer per omfang og terskler for treghet**: Støtter et globalt `Level` (`Debug` / `Info` / `Warn` / `Error` / `Off`), nivåstyring per omfang via `set_scope_level`, samt `set_slow_ms` eller konfigurasjon via miljøvariabler (`LOG_LEVEL`, `LOG_FORMAT`, `LOG_MAX_LEN`, `LOG_SLOW_MS`, `LOG_HTTP_SLOW_MS`, `LOG_RPC_SLOW_MS`, `LOG_PG_SLOW_MS`, `LOG_VK_SLOW_MS`).
- **Automatisk instrumentering i hele kjeden**:
  - **HTTP**: `@mw.TraceLog::with_log()` logger automatisk `[http]` med forespørselsmetode (`GET`/`PUT`/`POST` osv.), sti, spørringsstreng, statuskode, `ok`, klientens IP-adresse og tidsbruk `ms`.
  - **`hix` RPC**: `@core.RpcConfig::default().with_log()` logger sammen med `hix/gen` automatisk `[rpc]`-funksjonsnavn, anrops-ID, dekodede forespørselsparametere (`#derive(Debug)`), responsstatus og statuskode, forretningsfeil, `ok` og tidsbruk `ms`.
  - **PostgreSQL**: `@pg` logger automatisk `[pg]`-node, databasenavn, SQL, parameterliste, `ok`, feil og tidsbruk `ms`.
  - **Valkey**: `@vk` logger automatisk `[vk]`-node, kommando eller pipelinesammendrag og parametere (passord i `AUTH` og `HELLO ... AUTH` maskeres automatisk som `"***"`), samt `ok`, feil og tidsbruk `ms`.

## Kom raskt i gang

```moonbit
// Initialisering i kode (standardnivået er Off for å unngå å påvirke tester og ytelsestester)
@log.setup(level=Info, format=Text)
@log.set_slow_ms("pg", 50.0)

// Eller initialiser fra miljøvariabler (f.eks. LOG_LEVEL=info LOG_FORMAT=json)
@log.init_from_env(key => @env.get_env_var(key))
@log.set_clock(@exec.now_ms)
```
