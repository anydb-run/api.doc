# log

Platformonafhankelijke bibliotheek voor gestructureerde logging (met ondersteuning voor `native`, `wasm`, `wasm-gc` en `js`), zonder interne pakketafhankelijkheden. Doorlooptijden worden uniform weergegeven in milliseconden met één decimaal (bijv. `ms=0.3`). Ondersteunt filteren op modulescope, automatische escalatie naar waarschuwingen bij trage verzoeken/query's en naadloze integratie met HTTP, `hix` RPC, PostgreSQL en Valkey.

## Kernfuncties

- **Veilige platformonafhankelijke uitvoer**: `native`/`js` schrijven standaard naar de standaarduitvoer, terwijl `wasm`/`wasm-gc` standaard een lege implementatie gebruiken (om een `spectest`-import te vermijden). In Cloudflare Workers koppelt [hio/cf](https://github.com/anydb-run/api/tree/main/hio/cf) automatisch de `console.debug`/`log`/`warn`/`error`-methoden van de host.
- **Uniforme notatie voor doorlooptijden (ms, één decimaal)**: met `@exec.now_us()` en `@log.us_to_ms(...)` worden monotone doorlooptijden met microsecondeprecisie gemeten, waarna `@log.ms` en `format_ms` deze uniform weergeven als een waarde in milliseconden met één decimaal (bijv. `ms=0.3`, `ms=12.0`).
- **Ondersteuning voor twee formaten**: ondersteunt het voor mensen leesbare `Text`-formaat (`INFO  [http] method=GET path=/health status=200 ok=true ms=0.4`) en het eenregelige `Json`-formaat (`{"ts":...,"level":"info","scope":"http",...,"ms":0.4}`).
- **Niveaus per scope en drempelwaarden voor traagheid**: ondersteunt een globaal `Level` (`Debug` / `Info` / `Warn` / `Error` / `Off`), afzonderlijke instellingen per scope via `set_scope_level` en configuratie via `set_slow_ms` of omgevingsvariabelen (`LOG_LEVEL`, `LOG_FORMAT`, `LOG_MAX_LEN`, `LOG_SLOW_MS`, `LOG_HTTP_SLOW_MS`, `LOG_RPC_SLOW_MS`, `LOG_PG_SLOW_MS`, `LOG_VK_SLOW_MS`).
- **Automatische instrumentatie door de hele keten**:
  - **HTTP**: `@mw.TraceLog::with_log()` legt automatisch de `[http]`-aanvraagmethode (`GET`/`PUT`/`POST` enz.), het pad, de querystring, de statuscode, `ok`, het IP-adres van de client en de doorlooptijd `ms` vast.
  - **`hix` RPC**: `@core.RpcConfig::default().with_log()` legt in combinatie met `hix/gen` automatisch de `[rpc]`-functienaam, aanroep-ID, gedecodeerde aanvraagparameters (`#derive(Debug)`), antwoordstatus en statuscode, fouten in de bedrijfslogica, `ok` en de doorlooptijd `ms` vast.
  - **PostgreSQL**: `@pg` legt automatisch de `[pg]`-node, databasenaam, SQL, parameterlijst, `ok`, fouten en doorlooptijd `ms` vast.
  - **Valkey**: `@vk` legt automatisch de `[vk]`-node, een samenvatting van het commando of de pipeline en de parameters vast (waarbij wachtwoorden in `AUTH` en `HELLO ... AUTH` automatisch worden gemaskeerd als `"***"`), evenals `ok`, fouten en de doorlooptijd `ms`.

## Snel aan de slag

```moonbit
// Initialisatie in code (standaardniveau is Off, om tests en benchmarks niet te beïnvloeden)
@log.setup(level=Info, format=Text)
@log.set_slow_ms("pg", 50.0)

// Of initialiseren vanuit omgevingsvariabelen (bijvoorbeeld LOG_LEVEL=info LOG_FORMAT=json)
@log.init_from_env(key => @env.get_env_var(key))
@log.set_clock(@exec.now_ms)
```
