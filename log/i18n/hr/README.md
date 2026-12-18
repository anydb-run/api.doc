# log

Višestruko platformna biblioteka za strukturirano logiranje (podržava `native`, `wasm`, `wasm-gc` i `js`), bez ovisnosti o internim paketima; sva vremena mjere se u milisekundama s jednom decimalom (npr. `ms=0.3`), podržano je filtriranje prema skupu modula te automatsko podizanje razine upozorenja za spore zahtjeve i upite, uz neometanu integraciju s HTTP-om, `hix` RPC-om, PostgreSQLom i Valkeyem.

## Ključne značajke

- **Siguran izlaz na svim platformama**: `native`/`js` zadanom ispisuju na standardni izlaz, dok `wasm`/`wasm-gc` zadanom koriste praznu implementaciju (kako bi se izbjegao uvoz `spectest`); u Cloudflare Workersima [hio/cf](https://github.com/anydb-run/api/tree/main/hio/cf) automatski mapira `console.debug`/`log`/`warn`/`error` domaćina.
- **Jedinstveni format vremena (ms, s jednom decimalom)**: Uz `@exec.now_us()` i `@log.us_to_ms(...)` bilježi se monotono vrijeme na razini mikrosekundi, a `@log.ms` i `format_ms` ujednačeno ga pretvaraju u vrijednost u milisekundama s jednom decimalom (npr. `ms=0.3` ili `ms=12.0`).
- **Podrška za dva formata**: Podržani su čitljivi `Text` (`INFO  [http] method=GET path=/health status=200 ok=true ms=0.4`) i jednostranični `Json` (`{"ts":...,"level":"info","scope":"http",...,"ms":0.4}`).
- **Razine skupa i pragovi spore radnje**: Podržane su globalna `Level` (`Debug` / `Info` / `Warn` / `Error` / `Off`), kontrola po skupu putem `set_scope_level` te konfiguracija putem `set_slow_ms` ili okolišnih varijabli (`LOG_LEVEL`, `LOG_FORMAT`, `LOG_MAX_LEN`, `LOG_SLOW_MS`, `LOG_HTTP_SLOW_MS`, `LOG_RPC_SLOW_MS`, `LOG_PG_SLOW_MS`, `LOG_VK_SLOW_MS`).
- **Automatsko bilježenje cijelog lanca**:
  - **HTTP**: `@mw.TraceLog::with_log()` automatski bilježi `[http]` metodu zahtjeva (`GET`/`PUT`/`POST` itd.), putanju, niz upita, statusni kod, `ok`, IP klijenta i vrijeme `ms`.
  - **`hix` RPC**: `@core.RpcConfig::default().with_log()` u kombinaciji s `hix/gen` automatski bilježi `[rpc]` naziv funkcije, ID poziva, dekodirane parametre zahtjeva (`#derive(Debug)`), status i statusni kod odgovora, poslovne pogreške, `ok` te vrijeme `ms`.
  - **PostgreSQL**: `@pg` automatski bilježi `[pg]` čvor, naziv baze, SQL, popis parametara, `ok`, pogreške i vrijeme `ms`.
  - **Valkey**: `@vk` automatski bilježi `[vk]` čvor, sažetak naredbe ili skladištenog postupka, parametre (lozinke iz `AUTH` i `HELLO ... AUTH` automatski se maskiraju kao `"***"`), `ok`, pogreške i vrijeme `ms`.

## Brzi početak

```moonbit
// Inicijalizacija koda (zadana razina je Off kako bi se izbjegao utjecaj na testove i usporedne testove)
@log.setup(level=Info, format=Text)
@log.set_slow_ms("pg", 50.0)

// Ili inicijalizacija iz okolišnih varijabli (primjerice LOG_LEVEL=info LOG_FORMAT=json)
@log.init_from_env(key => @env.get_env_var(key))
@log.set_clock(@exec.now_ms)
```
