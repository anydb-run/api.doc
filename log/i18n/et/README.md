# log

Ristplatvormiline struktureeritud logimisraamatukogu (toetab `native`, `wasm`, `wasm-gc` ja `js`), ilma sisemiste sõltuvusteta; kõik ajakulu väärtused väljendatakse millisekundites ja ühe kümnendkohaga (nt `ms=0.3`), toetatakse filtreerimist moodulipõhise ulatuse järgi, aeglased päringud/otsingud põhjustavad automaatselt hoiatuse taseme tõstmise ning integreeritakse sujuvalt HTTP, `hix` RPC, PostgreSQL ja Valkey-ga.

## Põhifunktsioonid

- **Ristplatvormiline turvaline väljund**: `native`/`js` väljundavad vaikimisi standardväljundisse, `wasm`/`wasm-gc` kasutavad vaikimisi tühja rakendust (et vältida `spectest` impordi lisamist); Cloudflare Workersi korral monteerib [hio/cf](https://github.com/anydb-run/api/tree/main/hio/cf) automaatselt võõrustaja `console.debug`/`log`/`warn`/`error`.
- **Ühtlane ajakulu vorming (ms, üks kümnendkoht)**: `@exec.now_us()` ja `@log.us_to_ms(...)` abil kogutakse mikrosekundipõhine monotoonne ajakulu, mida `@log.ms` ja `format_ms` ühtlustavad ühe kümnendkohaga millisekundiväärtusteks (nt `ms=0.3`, `ms=12.0`).
- **Kahe vormingu tugi**: toetab inimestele loetavat `Text`-vormingut (`INFO  [http] method=GET path=/health status=200 ok=true ms=0.4`) ja üheribalist `Json`-vormingut (`{"ts":...,"level":"info","scope":"http",...,"ms":0.4}`).
- **Ulatusetase ja aegluse lävend**: toetab globaalset `Level`-i (`Debug` / `Info` / `Warn` / `Error` / `Off`), `set_scope_level`-i abil ulatuspõhist juhtimist ning `set_slow_ms`-i või keskkonnamuutujate konfiguratsiooni (`LOG_LEVEL`, `LOG_FORMAT`, `LOG_MAX_LEN`, `LOG_SLOW_MS`, `LOG_HTTP_SLOW_MS`, `LOG_RPC_SLOW_MS`, `LOG_PG_SLOW_MS`, `LOG_VK_SLOW_MS`).
- **Kogu ahela automaatne mõõdistamine**:
  - **HTTP**: `@mw.TraceLog::with_log()` salvestab automaatselt `[http]` päringu meetodi (`GET`/`PUT`/`POST` jne), tee, päringustringi, olekukoodi, `ok`, kliendi IP ja ajakulu `ms`.
  - **`hix` RPC**: `@core.RpcConfig::default().with_log()` koos `hix/gen`-iga salvestab automaatselt `[rpc]` funktsiooni nime, kõne-ID, dekodeeritud päringuparameetrid (`#derive(Debug)`), vastuse oleku ja olekukoodi, ärivigu, `ok` ning ajakulu `ms`.
  - **PostgreSQL**: `@pg` salvestab automaatselt `[pg]` sõlme, andmebaasi nime, SQL-i, parameetrite loendi, `ok`, vea ja ajakulu `ms`.
  - **Valkey**: `@vk` salvestab automaatselt `[vk]` sõlme, käsu või torustiku kokkuvõtte, parameetrid (paroolid `AUTH` ja `HELLO ... AUTH` puhul varjatakse automaatselt `"***"`-ga), `ok`, vea ja ajakulu `ms`.

## Kiire alustamine

```moonbit
// Koodi algsäte (vaiketasemeks on Off, et mitte mõjutada teste ja võrdlusi)
@log.setup(level=Info, format=Text)
@log.set_slow_ms("pg", 50.0)

// Või algsäte keskkonnamuutujatest (nt LOG_LEVEL=info LOG_FORMAT=json)
@log.init_from_env(key => @env.get_env_var(key))
@log.set_clock(@exec.now_ms)
```
