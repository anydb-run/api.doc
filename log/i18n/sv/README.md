# log

Plattformsoberoende strukturerat loggningsbibliotek (stöder `native`, `wasm`, `wasm-gc` och `js`), utan interna paketberoenden. All tid mäts enhetligt i millisekunder med en decimal (t.ex. `ms=0.3`). Stöder filtrering per modulområde, automatisk uppgradering av varningar för långsamma anrop/frågor samt sömlös integration med HTTP, `hix` RPC, PostgreSQL och Valkey.

## Huvudfunktioner

- **Plattformsoberoende säker utmatning**: `native`/`js` skriver som standard till standardutmatning, medan `wasm`/`wasm-gc` som standard använder tom implementation (för att undvika import av `spectest`). I Cloudflare Workers monteras värdens `console.debug`/`log`/`warn`/`error` automatiskt av [hio/cf](https://github.com/anydb-run/api/tree/main/hio/cf).
- **Enhetlig tidsformat (ms, med en decimal)**: Med hjälp av `@exec.now_us()` och `@log.us_to_ms(...)` samlas monotona tider in på mikrosekundnivå. `@log.ms` och `format_ms` renderar sedan enhetligt millisekundvärden med en decimal (t.ex. `ms=0.3` och `ms=12.0`).
- **Stöd för två format**: Stöder läsbart `Text`-format (`INFO  [http] method=GET path=/health status=200 ok=true ms=0.4`) och enkelradigt `Json`-format (`{"ts":...,"level":"info","scope":"http",...,"ms":0.4}`).
- **Nivåer för områden och tröskelvärden för långsamhet**: Stöder global `Level` (`Debug` / `Info` / `Warn` / `Error` / `Off`), områdesstyrd inställning med `set_scope_level` samt `set_slow_ms` eller konfiguration via miljövariabler (`LOG_LEVEL`, `LOG_FORMAT`, `LOG_MAX_LEN`, `LOG_SLOW_MS`, `LOG_HTTP_SLOW_MS`, `LOG_RPC_SLOW_MS`, `LOG_PG_SLOW_MS`, `LOG_VK_SLOW_MS`).
- **Automatisk spårning i hela kedjan**:
  - **HTTP**: `@mw.TraceLog::with_log()` loggar automatiskt `[http]`: metod (`GET`/`PUT`/`POST` etc.), sökväg, query-sträng, statuskod, `ok`, klient-IP och tid i `ms`.
  - **`hix` RPC**: `@core.RpcConfig::default().with_log()` i kombination med `hix/gen` loggar automatiskt `[rpc]`: funktionsnamn, anrops-ID, deserialiserade anropsparametrar (`#derive(Debug)`), svarstatus och statuskod, affärsfel, `ok` samt tid i `ms`.
  - **PostgreSQL**: `@pg` loggar automatiskt `[pg]`: nod, databasnamn, SQL, parameterlista, `ok`, fel och tid i `ms`.
  - **Valkey**: `@vk` loggar automatiskt `[vk]`: nod, kommando eller sammanfattning av pipeline, parametrar (lösenord för `AUTH` och `HELLO ... AUTH` maskeras automatiskt till `"***"`), `ok`, fel och tid i `ms`.

## Snabbstart

```moonbit
// Initiera koden (standardnivå är Off för att undvika att påverka tester och prestandamätningar)
@log.setup(level=Info, format=Text)
@log.set_slow_ms("pg", 50.0)

// Eller initiera via miljövariabler (t.ex. LOG_LEVEL=info LOG_FORMAT=json)
@log.init_from_env(key => @env.get_env_var(key))
@log.set_clock(@exec.now_ms)
```
