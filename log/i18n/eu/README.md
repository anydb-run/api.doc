# log

Plataforma anitzeko egunkari egituratuetarako liburutegia (`native`, `wasm`, `wasm-gc` eta `js` onartzen ditu), barne-paketeen mendekotasunik gabe; iraupen-denbora guztiak milisegundotan eta hamartar batekin ematen ditu (adib. `ms=0.3`), modulu-esparruaren arabera iragaztea eta eskaera/kontsulta motelak automatikoki abisu-mailara igotzea ahalbidetzen ditu, eta HTTP, `hix` RPC, PostgreSQL eta Valkey-rekin arazorik gabe integratzen da.

## Ezaugarri nagusiak

- **Plataforma anitzeko irteera segurua**: `native`/`js` lehenespenez irteera estandarrera bidaltzen dute, eta `wasm`/`wasm-gc` lehenespenez inplementazio hutsa dute (`spectest` inportazioa gehitzea ekiditeko); Cloudflare Workers-en, [hio/cf](https://github.com/anydb-run/api/tree/main/hio/cf) bidez ostalariaren `console.debug`/`log`/`warn`/`error` automatikoki muntatzen dira.
- **Iraupen-denboraren formatu bateratua (ms, hamartar batekin)**: `@exec.now_us()` eta `@log.us_to_ms(...)` erabiliz mikrosegundo mailako iraupen-denbora monotonoa jasotzen da, eta `@log.ms` eta `format_ms` bidez modu bateratuan bihurtzen da hamartar bat duen milisegundotako balio batera (adib. `ms=0.3`, `ms=12.0`).
- **Bi formaturen euskarria**: gizakientzat irakurgarria den `Text` (`INFO  [http] method=GET path=/health status=200 ok=true ms=0.4`) eta lerro bakarreko `Json` (`{"ts":...,"level":"info","scope":"http",...,"ms":0.4}`) onartzen ditu.
- **Esparruaren araberako mailak eta moteltasun-atalaseak**: `Level` globala (`Debug` / `Info` / `Warn` / `Error` / `Off`), `set_scope_level` bidezko domeinuaren araberako kontrola eta `set_slow_ms` edo ingurune-aldagaien bidezko konfigurazioa onartzen ditu (`LOG_LEVEL`, `LOG_FORMAT`, `LOG_MAX_LEN`, `LOG_SLOW_MS`, `LOG_HTTP_SLOW_MS`, `LOG_RPC_SLOW_MS`, `LOG_PG_SLOW_MS`, `LOG_VK_SLOW_MS`).
- **Prozesu osoko instrumentazio automatikoa**:
  - **HTTP**: `@mw.TraceLog::with_log()`-k automatikoki erregistratzen ditu `[http]` eskaeraren metodoa (`GET`/`PUT`/`POST` etab.), bidea, kontsulta-katea, egoera-kodea, `ok`, bezeroaren IPa eta `ms`-tan neurtutako iraupena.
  - **`hix` RPC**: `@core.RpcConfig::default().with_log()`-k `hix/gen`-rekin batera automatikoki erregistratzen ditu `[rpc]` funtzioaren izena, deiaren IDa, deskodetutako eskaera-parametroak (`#derive(Debug)`), erantzunaren egoera eta egoera-kodea, negozio-erroreak, `ok` eta `ms`-tan neurtutako iraupena.
  - **PostgreSQL**: `@pg`-k automatikoki erregistratzen ditu `[pg]` nodoa, datu-basearen izena, SQLa, parametro-zerrenda, `ok`, erroreak eta `ms`-tan neurtutako iraupena.
  - **Valkey**: `@vk`-k automatikoki erregistratzen ditu `[vk]` nodoa, komandoaren edo pipeline-aren laburpena, parametroak (`AUTH` eta `HELLO ... AUTH` komandoen pasahitzak automatikoki `"***"` gisa maskaratuz), `ok`, erroreak eta `ms`-tan neurtutako iraupena.

## Hasiera azkarra

```moonbit
// Kodearen bidezko hasieraketa (lehenetsitako maila Off da, probetan eta errendimendu-neurketetan eraginik ez izateko)
@log.setup(level=Info, format=Text)
@log.set_slow_ms("pg", 50.0)

// Edo ingurune-aldagaietatik hasieratzea (adibidez, LOG_LEVEL=info LOG_FORMAT=json)
@log.init_from_env(key => @env.get_env_var(key))
@log.set_clock(@exec.now_ms)
```
