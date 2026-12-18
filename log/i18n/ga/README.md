# log

Leabharlog struchtúrtha ilphléatfhoirmneach (a tacaíonn le `native`, `wasm`, `wasm-gc`, `js`), gan aon spleáchas ar phacáistí inmheánacha, amanna aonaithe i milimeindí le ceann ceadán amháin (mar shampla `ms=0.3`), scaoileadh de réir raon modúil, gáireadh fás uathoibríoch do cheistí mall / do chuardaigh mall, agus comhchuíocht gan ghéarú le HTTP, `hix` RPC, PostgreSQL agus Valkey.

## Gnéithe lárnacha

- **Aschur sláinte ilphléatfhoirmneach**: aschur `native`/`js` chuig aschur caighdeánach de ghnáth, tairbhe nua-folamh de ghnáth do `wasm`/`wasm-gc` (chun importáil `spectest` a sheachaint); faoi Cloudflare Workers, ceanglaítear go huathoibríoch ag [hio/cf](https://github.com/anydb-run/api/tree/main/hio/cf) ghnóth an óstach `console.debug`/`log`/`warn`/`error`.
- **Formáid ama aonaithe (ms, ceann ceadán amháin)**: bailíonn `@exec.now_us()` agus `@log.us_to_ms(...)` amanna aonair ag leibhéal micrimeindí, á rindreáil go hanamha ag `@log.ms` agus `format_ms` ina luach milimeindí le ceann ceadán amháin (mar shampla `ms=0.3`, `ms=12.0`).
- **Tacaíocht dhá fhrormáid**: tacaíonn le `Text` inléite do dhaoine (`INFO  [http] method=GET path=/health status=200 ok=true ms=0.4`) agus `Json` aonliníne (`{"ts":...,"level":"info","scope":"http",...,"ms":0.4}`).
- **Leibhéil raon agus tairsí mall**: tacaíonn le `Level` uileghlach (`Debug` / `Info` / `Warn` / `Error` / `Off`), rialú de réir raon le `set_scope_level`, agus cumraíocht le `set_slow_ms` nó athréimse éiceachórais (`LOG_LEVEL`, `LOG_FORMAT`, `LOG_MAX_LEN`, `LOG_SLOW_MS`, `LOG_HTTP_SLOW_MS`, `LOG_RPC_SLOW_MS`, `LOG_PG_SLOW_MS`, `LOG_VK_SLOW_MS`).
- **Pointáil uathoibríoch ar an tslabhra iomlán**:
  - **HTTP**: Taifeadann `@mw.TraceLog::with_log()` go huathoibríoch modh an iarratais `[http]` (`GET`/`PUT`/`POST` srl.), an conair, an teaghrán ceiste, an cód stádais, `ok`, seoladh IP an chliaint agus an t-am a thóg sé `ms`.
  - **RPC `hix`**: I gcomhar le `hix/gen`, taifeadann `@core.RpcConfig::default().with_log()` go huathoibríoch ainm na feidhme `[rpc]`, ID an ghlao, paraiméadair an iarratais tar éis iad a dhíchódú (`#derive(Debug)`), stádas agus cód stádais na freagartha, earráidí gnó, `ok` agus an t-am a thóg sé `ms`.
  - **PostgreSQL**: Taifeadann `@pg` go huathoibríoch an nód `[pg]`, ainm an bhunachair sonraí, SQL, liosta na bparaiméadar, `ok`, earráidí agus an t-am a thóg sé `ms`.
  - **Valkey**: Taifeadann `@vk` go huathoibríoch an nód `[vk]`, achoimre ar an ordú nó ar an bpíblíne, paraiméadair (déantar pasfhocail `AUTH` agus `HELLO ... AUTH` a cheilt go huathoibríoch le `"***"`), `ok`, earráidí agus an t-am a thóg sé `ms`.

## Tús a chur leis go tapa

```moonbit
// An cód a thúsú (is é Off an leibhéal réamhshocraithe, chun cur isteach ar thástálacha agus ar thagarmhairc a sheachaint)
@log.setup(level=Info, format=Text)
@log.set_slow_ms("pg", 50.0)

// Nó é a thúsú ó athróga comhshaoil (mar shampla LOG_LEVEL=info LOG_FORMAT=json)
@log.init_from_env(key => @env.get_env_var(key))
@log.set_clock(@exec.now_ms)
```
