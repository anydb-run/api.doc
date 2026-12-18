# log

Kitêba logên avahîdar a pir-platformî (piştgiriya `native`, `wasm`, `wasm-gc`, `js`), bêyî girêdayîbûna pakêtên hundirîn, dem bi awayekî yekgirtî bi mîlîçirkeyan tê pîvan û yek xal piştî virgülê tê parastin (mînak `ms=0.3`), piştgiriya parzûnkirina li gorî qada modulê, bilindkirina otomatîk a hişyariyê ji bo daxwazên hêdî/lêpirsînên hêdî, û yekbûna bêkêmasî bi HTTP, `hix` RPC, PostgreSQL û Valkey.

## Taybetmendiyên bingehîn

- **Derxistina ewle ya pir-platformî**: `native`/`js` bi awayê bingehîn derdixin derveyî standardê, `wasm`/`wasm-gc` bi awayê bingehîn pêkanîna vala (da ku importkirina `spectest` neyê zêdekirin); di Cloudflare Workers de ji hêla [hio/cf](https://github.com/anydb-run/api/tree/main/hio/cf) ve bi awayê otomatîk `console.debug`/`log`/`warn`/`error` ê hostê tê girêdan.
- **Formata yekgirtî ya demê (ms, bi yek xal piştî virgülê)**: bi alîkariya `@exec.now_us()` û `@log.us_to_ms(...)` dema monotonek a asta mîkroçirkeyan tê berhevkirin; paşê `@log.ms` û `format_ms` wê bi awayekî yekgirtî vediguherînin nirxekî mîlîçirkeyan bi yek xal piştî virgülê (mînak `ms=0.3`, `ms=12.0`).
- **Piştgiriya du formatan**: piştgiriya `Text` a ku mirov dikare bixwîne (`INFO  [http] method=GET path=/health status=200 ok=true ms=0.4`) û `Json` a yek-satirî (`{"ts":...,"level":"info","scope":"http",...,"ms":0.4}`).
- **Astên qadê û sînorên hêdî**: piştgiriya `Level` a giştî (`Debug` / `Info` / `Warn` / `Error` / `Off`), kontrolkirina qadan bi `set_scope_level`, û mîhengkirina `set_slow_ms` an guherbarên hawîrdorê (`LOG_LEVEL`, `LOG_FORMAT`, `LOG_MAX_LEN`, `LOG_SLOW_MS`, `LOG_HTTP_SLOW_MS`, `LOG_RPC_SLOW_MS`, `LOG_PG_SLOW_MS`, `LOG_VK_SLOW_MS`).
- **Nîşankirina otomatîk a tevahiya zincîrê**:
  - **HTTP**: `@mw.TraceLog::with_log()` bi awayê otomatîk rêbaza daxwazê (`GET`/`PUT`/`POST` hwd.), rê, rêza pirsan, koda rewşê, `ok`, IP-ya xerîdar û dema `ms` ya `[http]` tomar dike.
  - **`hix` RPC**: `@core.RpcConfig::default().with_log()` bi `hix/gen` re bi awayê otomatîk navê fonksiyonê, ID-ya bangkirinê, parametreyên daxwazê yên dekodekirî (`#derive(Debug)`), rewş û koda bersivê, xeletiyên kar, `ok` û dema `ms` ya `[rpc]` tomar dike.
  - **PostgreSQL**: `@pg` bi awayê otomatîk noka `[pg]`, navê bingeha daneyan, SQL, lîsteya parametreyan, `ok`, xeletî û dema `ms` tomar dike.
  - **Valkey**: `@vk` bi awayê otomatîk noka `[vk]`, kurtasîya ferman an rêza fermanan, parametre (şîfreyên `AUTH` û `HELLO ... AUTH` bi awayê otomatîk tên veşartin wek `"***"`), `ok`, xeletî û dema `ms` tomar dike.

## Destpêka bilez

```moonbit
// Destpêkirina kodê (asta bingehîn Off e, da ku bandor li ceribandin û pîvanan neke)
@log.setup(level=Info, format=Text)
@log.set_slow_ms("pg", 50.0)

// An jî destpêkirin bi guherbarên hawîrdorê (mînak LOG_LEVEL=info LOG_FORMAT=json)
@log.init_from_env(key => @env.get_env_var(key))
@log.set_clock(@exec.now_ms)
```
