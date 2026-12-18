# log

Kryssplattformstrukturert loggbibliotek (støttar `native`, `wasm`, `wasm-gc`, `js`), null interne pakkeavhengigheiter, varigheit alltid i millisekund med éin desimal (t.d. `ms=0.3`), filtrering etter modulområde, automatisk eskalering til varsel ved langsame førespurnader/langsame spørjingar, og sømlaus integrasjon med HTTP, `hix` RPC, PostgreSQL og Valkey.

## Kjerneegenskaper

- **Trygg kryssplattformutskrift**: `native`/`js` skriv som standard til standard utskrift, `wasm`/`wasm-gc` har tom implementering som standard (for å unngå å trekke inn `spectest`-import); på Cloudflare Workers vert [hio/cf](https://github.com/anydb-run/api/tree/main/hio/cf) automatisk festa til verten sin `console.debug`/`log`/`warn`/`error`.
- **Einsarta tidsformat for varigheit (ms, éin desimal)**: Med hjelp av `@exec.now_us()` og `@log.us_to_ms(...)` hentar vi inn mikrosekundnivå varigheit med monoton klokke, og `@log.ms` og `format_ms` renderar det einsarta til millisekundverdiar med éin desimal (t.d. `ms=0.3`, `ms=12.0`).
- **Støtte for to format**: Støttar menneskeleg lesbar `Text` (`INFO  [http] method=GET path=/health status=200 ok=true ms=0.4`) og éinlinja `Json` (`{"ts":...,"level":"info","scope":"http",...,"ms":0.4}`).
- **Områdenivå og terskel for langsamheit**: Støttar global `Level` (`Debug` / `Info` / `Warn` / `Error` / `Off`), `set_scope_level` for områdevis kontroll, samt `set_slow_ms` eller konfigurasjon via miljøvariablar (`LOG_LEVEL`, `LOG_FORMAT`, `LOG_MAX_LEN`, `LOG_SLOW_MS`, `LOG_HTTP_SLOW_MS`, `LOG_RPC_SLOW_MS`, `LOG_PG_SLOW_MS`, `LOG_VK_SLOW_MS`).
- **Automatisk punktmerking gjennom heile kjeda**:
  - **HTTP**: `@mw.TraceLog::with_log()` registrerer automatisk `[http]`-forespørselsmetoden (`GET`/`PUT`/`POST` osv.), banen, søkjestranga, statuskoden, `ok`, klient-IP-en og tidsbruken `ms`.
  - **`hix` RPC**: `@core.RpcConfig::default().with_log()` registrerer saman med `hix/gen` automatisk `[rpc]`-funksjonsnamnet, kall-ID-en, dei deserialiserte forespørselsparametrane (`#derive(Debug)`), responsstatusen og statuskoden, forretningsfeilen, `ok` og tidsbruken `ms`.
  - **PostgreSQL**: `@pg` registrerer automatisk `[pg]`-noden, databasenamnet, SQL-en, parameterlista, `ok`, feilen og tidsbruken `ms`.
  - **Valkey**: `@vk` registrerer automatisk `[vk]`-noden, kommandoen eller oversikta over pipelinear, parametrane (løyndomane i `AUTH` og `HELLO ... AUTH` blir automatisk maskerte som `"***"`), `ok`, feilen og tidsbruken `ms`.

## Kom i gang raskt

```moonbit
// Initialiser kode (standardnivået er Off for å unngå påverknad på testar og benchmarkar)
@log.setup(level=Info, format=Text)
@log.set_slow_ms("pg", 50.0)

// Eller initialiser frå miljøvariablar (til dømes LOG_LEVEL=info LOG_FORMAT=json)
@log.init_from_env(key => @env.get_env_var(key))
@log.set_clock(@exec.now_ms)
```
