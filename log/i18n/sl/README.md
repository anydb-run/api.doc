# log

Večplatformna knjižnica za strukturirano beleženje (podpira `native`, `wasm`, `wasm-gc` in `js`), brez odvisnosti od notranjih paketov; trajanje je enotno izraženo v milisekundah z eno decimalko (npr. `ms=0.3`). Podpira filtriranje po obsegih modulov, samodejno povišanje počasnih zahtevkov/poizvedb v opozorila ter nemoteno povezovanje s protokolom HTTP, `hix` RPC, PostgreSQL in Valkey.

## Ključne značilnosti

- **Varen izpis na več platformah**: `native`/`js` privzeto izpisujeta na standardni izhod, `wasm`/`wasm-gc` pa imata privzeto prazno implementacijo (da se izogneta uvozu `spectest`); v okolju Cloudflare Workers [hio/cf](https://github.com/anydb-run/api/tree/main/hio/cf) samodejno poveže gostiteljeve funkcije `console.debug`/`log`/`warn`/`error`.
- **Enoten format trajanja (ms, z eno decimalko)**: `@exec.now_us()` in `@log.us_to_ms(...)` omogočata merjenje monotonoga trajanja z natančnostjo mikrosekund, `@log.ms` in `format_ms` pa ga enotno prikažeta kot vrednost v milisekundah z eno decimalko (npr. `ms=0.3`, `ms=12.0`).
- **Podpora dvema formatoma**: človeku berljiv format `Text` (`INFO  [http] method=GET path=/health status=200 ok=true ms=0.4`) in enovrstični format `Json` (`{"ts":...,"level":"info","scope":"http",...,"ms":0.4}`).
- **Ravni obsegov in pragovi počasnosti**: podpira globalno raven `Level` (`Debug` / `Info` / `Warn` / `Error` / `Off`), nadzor posameznih obsegov s `set_scope_level` ter konfiguracijo s `set_slow_ms` ali okoljskimi spremenljivkami (`LOG_LEVEL`, `LOG_FORMAT`, `LOG_MAX_LEN`, `LOG_SLOW_MS`, `LOG_HTTP_SLOW_MS`, `LOG_RPC_SLOW_MS`, `LOG_PG_SLOW_MS`, `LOG_VK_SLOW_MS`).
- **Samodejno beleženje po celotni verigi**:
  - **HTTP**: `@mw.TraceLog::with_log()` samodejno beleži za zahtevke `[http]` metodo (`GET`/`PUT`/`POST` itd.), pot, poizvedbeni niz, kodo stanja, vrednost `ok`, IP-naslov odjemalca in trajanje `ms`.
  - **`hix` RPC**: `@core.RpcConfig::default().with_log()` skupaj s `hix/gen` samodejno beleži za klice `[rpc]` ime funkcije, ID klica, dekodirane parametre zahtevka (`#derive(Debug)`), stanje odziva in kodo stanja, poslovne napake, vrednost `ok` ter trajanje `ms`.
  - **PostgreSQL**: `@pg` samodejno beleži za dogodke `[pg]` vozlišče, ime baze, SQL, seznam parametrov, vrednost `ok`, napake in trajanje `ms`.
  - **Valkey**: `@vk` samodejno beleži za dogodke `[vk]` vozlišče, povzetek ukaza ali cevovoda, parametre (gesla v `AUTH` in `HELLO ... AUTH` samodejno zakrije z `"***"`), vrednost `ok`, napake in trajanje `ms`.

## Hiter začetek

```moonbit
// Inicializacija v kodi (privzeta raven je Off, da ne vpliva na teste in meritve zmogljivosti)
@log.setup(level=Info, format=Text)
@log.set_slow_ms("pg", 50.0)

// Ali inicializacija iz okoljskih spremenljivk (npr. LOG_LEVEL=info LOG_FORMAT=json)
@log.init_from_env(key => @env.get_env_var(key))
@log.set_clock(@exec.now_ms)
```
