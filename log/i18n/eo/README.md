# log

Platforma-transa strukturita ĵurnalo-libro (subtenanta `native`, `wasm`, `wasm-gc`, `js`), sen internaj pakaĵaj dependecoj; daŭroj unuforme en milisekundoj kun unu postkoma cifero (ekz. `ms=0.3`); subtenas filtradon laŭ modulaj ampleksoj, aŭtomatan altgradigon de avertoj por malrapidaj petoj/kviroj, kaj senŝvelan integriĝon kun HTTP, `hix` RPC, PostgreSQL kaj Valkey.

## Ĉefaj ecoj

- **Platforma-transa sekura eligo**: `native`/`js` defaŭte eligas al la norma eligo, `wasm`/`wasm-gc` defaŭte havas malplenan realigon (por eviti enkondukon de `spectest`-importoj); en Cloudflare Workers, [hio/cf](https://github.com/anydb-run/api/tree/main/hio/cf) aŭtomate ligas la gastajn `console.debug`/`log`/`warn`/`error`.
- **Unuforma formato de daŭro (ms, kun unu postkoma cifero)**: Per `@exec.now_us()` kaj `@log.us_to_ms(...)` oni kolektas monotonajn daŭrojn je mikrosekunda precizeco; `@log.ms` kaj `format_ms` unuforme ilin bildigas kiel milisekundajn valorojn kun unu postkoma cifero (ekz. `ms=0.3`, `ms=12.0`).
- **Subteno de du formatoj**: Subtenas homlegeblan `Text` (`INFO  [http] method=GET path=/health status=200 ok=true ms=0.4`) kaj unulinian `Json` (`{"ts":...,"level":"info","scope":"http",...,"ms":0.4}`).
- **Niveloj de amplekso kaj sojloj por malrapideco**: Subtenas tutan `Level` (`Debug` / `Info` / `Warn` / `Error` / `Off`), arean kontrolon per `set_scope_level`, kaj agordon per `set_slow_ms` aŭ medikaj variabloj (`LOG_LEVEL`, `LOG_FORMAT`, `LOG_MAX_LEN`, `LOG_SLOW_MS`, `LOG_HTTP_SLOW_MS`, `LOG_RPC_SLOW_MS`, `LOG_PG_SLOW_MS`, `LOG_VK_SLOW_MS`).
- **Aŭtomata markado de la tuta ligilo**:
  - **HTTP**: `@mw.TraceLog::with_log()` aŭtomate registras la petmetodon (`GET`/`PUT`/`POST` ktp.), vojon, serĉan katenon, statuskodon, `ok`, klientan IP-adreson kaj la daŭron `ms` de `[http]`.
  - **`hix` RPC**: `@core.RpcConfig::default().with_log()` kune kun `hix/gen` aŭtomate registras la funkcion nomon de `[rpc]`, la alvokan ID-on, la malkoditajn petparametrojn (`#derive(Debug)`), la respondan staton kaj statuskodon, komercajn erarojn, `ok` kaj la daŭron `ms`.
  - **PostgreSQL**: `@pg` aŭtomate registras la nodon, nomon de la datumbazo, SQL, liston de parametroj, `ok`, erarojn kaj la daŭron `ms` de `[pg]`.
  - **Valkey**: `@vk` aŭtomate registras la nodon, resumon de komando aŭ pafvico, parametrojn (aŭtomate maskante pasvortojn en `AUTH` kaj `HELLO ... AUTH` per `"***"`), `ok`, erarojn kaj la daŭron `ms` de `[vk]`.

## Rapida komenco

```moonbit
// Koda inicialigo (la defaŭlta nivelo estas Off, por ne influi testojn kaj benchmarkojn)
@log.setup(level=Info, format=Text)
@log.set_slow_ms("pg", 50.0)

// Aŭ inicialigo per medikaj variabloj (ekz. LOG_LEVEL=info LOG_FORMAT=json)
@log.init_from_env(key => @env.get_env_var(key))
@log.set_clock(@exec.now_ms)
```
