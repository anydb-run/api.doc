# log

Llyfrgell logiau strwythuredig amlbwrw (sy'n cefnogi `native`, `wasm`, `wasm-gc` a `js`), heb ddibyniaethau ar becynnau mewnol; mae amseroedd i gyd yn cael eu mesur yn milieiliadau ac yn cael eu cadw â un lle degol (er enghraifft `ms=0.3`); mae'n cefnogi hidlo yn ôl cwmpas modiwl, ynghyd â hysbysiadau awtomatig pan fydd gofyniadau neu ymholiadau araf yn uwchraddio, ac mae'n integreiddio'n ddi-dor â HTTP, `hix` RPC, PostgreSQL a Valkey.

## Prif nodweddion

- **Allbynnu diogel amlbwrw**: mae `native`/`js` yn allbynnu'n ddiofyn i'r allbynnu safonol, tra bod `wasm`/`wasm-gc` yn defnyddio gweithrediad gwag yn ddiofyn (er mwyn osgoi mewnforio `spectest`); o dan Cloudflare Workers, mae [hio/cf](https://github.com/anydb-run/api/tree/main/hio/cf) yn clymu'n awtomatig `console.debug`/`log`/`warn`/`error` y gwesteiwr.
- **Fformat unffurf ar gyfer amseroedd (ms, â un lle degol)**: drwy `@exec.now_us()` a `@log.us_to_ms(...)` casglir amseroedd monotonig ar lefel ficroeiliad, ac yna mae `@log.ms` a `format_ms` yn eu troi'n unffurf i werthoedd milieiliad ag un lle degol (er enghraifft `ms=0.3`, `ms=12.0`).
- **Cefnogaeth dwy fformat**: mae'n cefnogi `Text` sy'n hawdd i ddynolion ei ddarllen (`INFO  [http] method=GET path=/health status=200 ok=true ms=0.4`) a `Json` un llinell (`{"ts":...,"level":"info","scope":"http",...,"ms":0.4}`).
- **Lefelau cwmpas ac trothwyon araf**: mae'n cefnogi `Level` cyffredinol (`Debug` / `Info` / `Warn` / `Error` / `Off`), rheoli cwmpasau ar wahân drwy `set_scope_level`, ynghyd â `set_slow_ms` neu osodiadau amgylcheddol (`LOG_LEVEL`, `LOG_FORMAT`, `LOG_MAX_LEN`, `LOG_SLOW_MS`, `LOG_HTTP_SLOW_MS`, `LOG_RPC_SLOW_MS`, `LOG_PG_SLOW_MS`, `LOG_VK_SLOW_MS`).
- **Tagio awtomatig ar hyd y gadwyn gyfan**:
  - **HTTP**: mae `@mw.TraceLog::with_log()` yn cofnodi'n awtomatig ffordd y cais `[http]` (`GET`/`PUT`/`POST` ac ati), y llwybr, y chwiliad, y cod statws, `ok`, IP y cwsmer a'r amser `ms`.
  - **`hix` RPC**: `@core.RpcConfig::default().with_log()` gyda `hix/gen` yn cofroddi'n awtomatig enw ffwythiant `[rpc]`, ID galw, paramedrau'r cais wedi eu dadgodio (`#derive(Debug)`), cyflwr a chod cyflwr ymateb, gwallau busnes, `ok` ac amser `ms`.
  - **PostgreSQL**: `@pg` yn cofroddi'n awtomatig nodd `[pg]`, enw'r datastôr, SQL, rhestr paramedrau, `ok`, gwall ac amser `ms`.
  - **Valkey**: `@vk` yn cofroddi'n awtomatig nodd `[vk]`, crynodeb gorchymyn neu phwyllsreth, paramedrau (cyfrineiriau `AUTH` a `HELLO ... AUTH` yn awtomatig wedi eu cuddio fel `"***"`), `ok`, gwall ac amser `ms`.

## Dechrau'n gyflym

```moonbit
// Cychwyn y cod (y lefel ddiofyn yw Off, er mwyn osgoi effaith ar brofion a mesuriadau perfformiad)
@log.setup(level=Info, format=Text)
@log.set_slow_ms("pg", 50.0)

// Neu cychwyn o osodiadau amgylcheddol (er enghraifft LOG_LEVEL=info LOG_FORMAT=json)
@log.init_from_env(key => @env.get_env_var(key))
@log.set_clock(@exec.now_ms)
```
