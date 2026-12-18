# log

Többplatformos, strukturált naplókönyvtár (`native`, `wasm`, `wasm-gc`, `js` támogatásával), belső csomagfüggőség nélkül. Az időmérés egységesen millimásodpercben történik, egy tizedesjegy pontossággal (pl. `ms=0.3`). Modul szerinti szűrést, lassú kérések/lassú lekérdezések automatikus riasztás-szintemelését, valamint zökkenőmentes integrációt biztosít az HTTP-höz, az `hix` RPC-hez, a PostgreSQL-hez és a Valkey-hez.

## Főbb jellemzők

- **Többplatformos biztonságos kimenet**: A `native`/`js` alapértelmezés szerint a standard kimenetre ír, a `wasm`/`wasm-gc` alapértelmezés szerint üres implementációt használ (a `spectest` importálásának elkerülése érdekében). Cloudflare Workers környezetben a [hio/cf](https://github.com/anydb-run/api/tree/main/hio/cf) automatikusan csatolja a gazdagép `console.debug`/`log`/`warn`/`error` funkcióit.
- **Egységes időmérési formátum (ms, egy tizedesjegy)**: Az `@exec.now_us()` és az `@log.us_to_ms(...)` segítségével mikromásodperces pontosságú monotón időt rögzít, amelyet az `@log.ms` és a `format_ms` egységesen, egy tizedesjegy pontossággal millimásodperces értékké alakít (pl. `ms=0.3`, `ms=12.0`).
- **Kétféle formátum támogatása**: Támogatja az ember által olvasható `Text` formátumot (`INFO  [http] method=GET path=/health status=200 ok=true ms=0.4`), valamint az egy soros `Json` formátumot (`{"ts":...,"level":"info","scope":"http",...,"ms":0.4}`).
- **Szintek és lassúsági küszöbértékek**: Támogatja a globális `Level` szinteket (`Debug` / `Info` / `Warn` / `Error` / `Off`), a `set_scope_level` segítségével történő tartományonkénti szabályozást, valamint a `set_slow_ms` vagy a környezeti változók (`LOG_LEVEL`, `LOG_FORMAT`, `LOG_MAX_LEN`, `LOG_SLOW_MS`, `LOG_HTTP_SLOW_MS`, `LOG_RPC_SLOW_MS`, `LOG_PG_SLOW_MS`, `LOG_VK_SLOW_MS`) általi konfigurálást.
- **Teljes láncolatú automatikus mérőpontok**:
  - **HTTP**: Az `@mw.TraceLog::with_log()` automatikusan rögzíti a `[http]` kérés HTTP-módszerét (`GET`/`PUT`/`POST` stb.), az útvonalat, a lekérdezési paramétereket, a státuszkódot, az `ok` értéket, a kliens IP-címét és az `ms` időt.
  - **`hix` RPC**: Az `@core.RpcConfig::default().with_log()` az `hix/gen` segítségével automatikusan rögzíti a `[rpc]` függvény nevét, a hívásazonosítót, a dekódolt kérésparamétereket (`#derive(Debug)`), a válasz státuszát és státuszkódját, az üzleti hibákat, az `ok` értéket, valamint az `ms` időt.
  - **PostgreSQL**: Az `@pg` automatikusan rögzíti a `[pg]` csomópontot, az adatbázis nevét, az SQL-lekérdezést, a paraméterlistát, az `ok` értéket, a hibákat és az `ms` időt.
  - **Valkey**: Az `@vk` automatikusan rögzíti a `[vk]` csomópontot, a parancs vagy a pipeline összefoglalását, a paramétereket (az `AUTH` és a `HELLO ... AUTH` jelszavait automatikusan `"***"` értékre maszkolja), az `ok` értéket, a hibákat és az `ms` időt.

## Gyors kezdés

```moonbit
// A kód inicializálása (alapértelmezett szint: Off, hogy ne befolyásolja a teszteket és a benchmarkokat)
@log.setup(level=Info, format=Text)
@log.set_slow_ms("pg", 50.0)

// Vagy inicializálás környezeti változókkal (például LOG_LEVEL=info LOG_FORMAT=json)
@log.init_from_env(key => @env.get_env_var(key))
@log.set_clock(@exec.now_ms)
```
