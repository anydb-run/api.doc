# log

Maktaba ya kumbukumbu zilizopangiliwa inayofanya kazi kwenye majukwaa mbalimbali (inaunga mkono `native`, `wasm`, `wasm-gc` na `js`), bila utegemezi wowote wa paketi za ndani, ambapo muda wote uliotumika huonyeshwa kwa milisekunde kwa sehemu moja ya desimali (k.m. `ms=0.3`), inaunga mkono kuchuja kwa upeo wa moduli, kuinua kiotomatiki kiwango cha tahadhari kwa maombi na maswali yanayochelewa, pamoja na kuunganishwa bila mshono na HTTP, `hix` RPC, PostgreSQL na Valkey.

## Sifa kuu

- **Utoaji salama kwenye majukwaa mbalimbali**: `native`/`js` kwa chaguo-msingi hutuma kwenye matokeo ya kawaida, huku `wasm`/`wasm-gc` zikitumia utekelezaji usiofanya kitu (ili kuepuka kuleta uagizaji wa `spectest`); kwenye Cloudflare Workers, [hio/cf](https://github.com/anydb-run/api/tree/main/hio/cf) hupachika kiotomatiki `console.debug`/`log`/`warn`/`error` za mwenyeji.
- **Muundo uliounganishwa wa muda uliotumika (ms, sehemu moja ya desimali)**: `@exec.now_us()` na `@log.us_to_ms(...)` hupima muda uliotumika kwa saa isiyorudi nyuma kwa usahihi wa mikrosekunde, kisha `@log.ms` na `format_ms` huuonyesha kwa muundo uliounganishwa wa milisekunde zenye sehemu moja ya desimali (k.m. `ms=0.3` na `ms=12.0`).
- **Uungaji mkono wa miundo miwili**: Inaunga mkono `Text` inayosomeka kwa binadamu (`INFO  [http] method=GET path=/health status=200 ok=true ms=0.4`) na `Json` ya mstari mmoja (`{"ts":...,"level":"info","scope":"http",...,"ms":0.4}`).
- **Viwango vya upeo na vikingiti vya ucheleweshaji**: Inaunga mkono `Level` ya jumla (`Debug` / `Info` / `Warn` / `Error` / `Off`), udhibiti wa kila upeo kupitia `set_scope_level`, pamoja na `set_slow_ms` au usanidi kupitia vigezo vya mazingira (`LOG_LEVEL`, `LOG_FORMAT`, `LOG_MAX_LEN`, `LOG_SLOW_MS`, `LOG_HTTP_SLOW_MS`, `LOG_RPC_SLOW_MS`, `LOG_PG_SLOW_MS`, `LOG_VK_SLOW_MS`).
- **Upimaji kiotomatiki katika mnyororo mzima**:
  - **HTTP**: `@mw.TraceLog::with_log()` hurekodi kiotomatiki mbinu ya ombi la `[http]` (`GET`/`PUT`/`POST` n.k.), njia, mfululizo wa hoja za utafutaji, msimbo wa hali, `ok`, IP ya mteja na muda uliotumika `ms`.
  - **`hix` RPC**: `@core.RpcConfig::default().with_log()` ikishirikiana na `hix/gen` hurekodi kiotomatiki jina la kitendakazi cha `[rpc]`, kitambulisho cha wito, vigezo vya ombi vilivyosimbuliwa (`#derive(Debug)`), hali ya jibu na msimbo wa hali, makosa ya biashara, `ok` na muda uliotumika `ms`.
  - **PostgreSQL**: `@pg` hurekodi kiotomatiki nodi ya `[pg]`, jina la hifadhidata, SQL, orodha ya vigezo, `ok`, makosa na muda uliotumika `ms`.
  - **Valkey**: `@vk` hurekodi kiotomatiki nodi ya `[vk]`, muhtasari wa amri au mfululizo wa amri, vigezo (nywila kwenye `AUTH` na `HELLO ... AUTH` hufichwa kiotomatiki na kuonyeshwa kama `"***"`), `ok`, makosa na muda uliotumika `ms`.

## Kuanza haraka

```moonbit
// Uanzishaji wa msimbo (kiwango cha chaguo-msingi ni Off, ili kuepuka kuathiri majaribio na vipimo vya kulinganisha utendaji)
@log.setup(level=Info, format=Text)
@log.set_slow_ms("pg", 50.0)

// Au anzisha kutoka kwa vigezo vya mazingira (k.m. LOG_LEVEL=info LOG_FORMAT=json)
@log.init_from_env(key => @env.get_env_var(key))
@log.set_clock(@exec.now_ms)
```
