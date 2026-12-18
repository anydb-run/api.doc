# log

Leabharlann logaichte structaraichte ioma-àrd-ùrlair (a' toirt taic do `native`, `wasm`, `wasm-gc` agus `js`), gun eisimeileachdan pacaigeachd taobh a-staigh, le h-ùinean air an tomhas ann am millisecondan agus air an cumail le aon àite-deicheach (m.e. `ms=0.3`), a' toirt taic do shìoladh a rèir raon nam modalan, comharran-àirde fèin-ghluasadach airson iarrtasan no ceistean slaodach, agus cothlamadh gu rèidh le HTTP, `hix` RPC, PostgreSQL agus Valkey.

## Prìomh fheartan

- **Tionndadh sàbhailte ioma-àrd-ùrlair**: `native`/`js` a' tionndadh gu toradh àbhaisteach aig àm àbhaisteach, `wasm`/`wasm-gc` a' cleachdadh cur-seachad falamh aig àm àbhaisteach (gus `spectest` a sheachnadh bho bhith air a thoirt a-steach); fo Cloudflare Workers, bidh [hio/cf](https://github.com/anydb-run/api/tree/main/hio/cf) a' ceangal `console.debug`/`log`/`warn`/`error` an t-ost gu fèin-obrachail.
- **Foirm-chùis aon-ghnèitheach (ms, le aon àite-deicheach)**: Le `@exec.now_us()` agus `@log.us_to_ms(...)`, thèid an t-ùine monotonic aig ìre mhicreasecond a chruinneachadh, agus thèid a thionndadh gu luach millisecond le aon àite-deicheach le `@log.ms` agus `format_ms` (m.e. `ms=0.3`, `ms=12.0`).
- **Taic do dhà chruth**: Taic do `Text` so-leughaidh do dhaoine (`INFO  [http] method=GET path=/health status=200 ok=true ms=0.4`) agus do `Json` aon-loidhne (`{"ts":...,"level":"info","scope":"http",...,"ms":0.4}`).
- **Ìrean raoin agus crìochan slaodach**: Taic do `Level` coitcheann (`Debug` / `Info` / `Warn` / `Error` / `Off`), smachd raon le `set_scope_level`, agus `set_slow_ms` no rèiteachadh tro chaochladairean àrainneachd (`LOG_LEVEL`, `LOG_FORMAT`, `LOG_MAX_LEN`, `LOG_SLOW_MS`, `LOG_HTTP_SLOW_MS`, `LOG_RPC_SLOW_MS`, `LOG_PG_SLOW_MS`, `LOG_VK_SLOW_MS`).
- **Comharrachadh fèin-ghluasadach air feadh an t-sreath gu lèir**:
  - **HTTP**: Bidh `@mw.TraceLog::with_log()` a' clàradh gu fèin-obrachail modh an iarrtais `[http]` (`GET`/`PUT`/`POST` is e.), an t-slighe, an sreath-lorgan, an còd-staid, `ok`, IP a' chlàig niuch agus an t-ùine `ms`.
  - **`hix` RPC**: Le `@core.RpcConfig::default().with_log()` a' co-ghiùlan le `hix/gen`, thèid ainm an fhunkshain `[rpc]`, ID an ghairm, paramadairean an iarrtais air an sgaoileadh (`#derive(Debug)`), staid is còd-staid an fhreagairt, mearachdan gnìomhachais, `ok` agus an t-ùine `ms` a chlàradh gu fèin-obrachail.
  - **PostgreSQL**：`@pg` a' aithisteach gu fèin nòd `[pg]`, ainm a' bhasa, SQL, liosta nan parameadair, `ok`, mearachdan agus ùine `ms`.
  - **Valkey**：`@vk` a' aithisteach gu fèin nòd `[vk]`, geàrr-chunntas air an òrdag no an sruth-lìn, na parameadair (gu fèin, fàileachadh facal-fuaise `AUTH` is `HELLO ... AUTH` gu `"***"`), `ok`, mearachdan agus ùine `ms`.

## Tòiseachadh luath

```moonbit
// Tòiseachadh a' chòd (ìre le làimh: Off, gus buaidh a sheachnadh air deuchainnean is bun-chomharrach)
@log.setup(level=Info, format=Text)
@log.set_slow_ms("pg", 50.0)

// No ùra-ghluasad bho theirmean àrainneachd (m.e. LOG_LEVEL=info LOG_FORMAT=json)
@log.init_from_env(key => @env.get_env_var(key))
@log.set_clock(@exec.now_ms)
```
