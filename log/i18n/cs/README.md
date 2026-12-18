# log

Multiplatformní knihovna pro strukturované protokoly (podporuje `native`, `wasm`, `wasm-gc` a `js`), bez závislostí na interních balíčcích. Časy se jednotně vyjadřují v milisekundách s jednou desetinnou místou (např. `ms=0.3`), podporuje se filtrování podle rozsahu modulu, automatické zvýšení úrovně upozornění při pomalých požadavcích či dotazech a plynulá integrace s HTTP, `hix` RPC, PostgreSQL a Valkey.

## Klíčové vlastnosti

- **Bezpečný výstup napříč platformami**: `native`/`js` standardně vypisují do standardního výstupu, `wasm`/`wasm-gc` používají výchozí prázdnou implementaci (aby se neimportoval `spectest`); v prostředí Cloudflare Workers hostitelské `console.debug`/`log`/`warn`/`error` automaticky namontuje [hio/cf](https://github.com/anydb-run/api/tree/main/hio/cf).
- **Jednotný formát času (ms, jedna desetinná místa)**: Pomocí `@exec.now_us()` a `@log.us_to_ms(...)` se zaznamenává monotónní čas na úrovni mikrosekund, který `@log.ms` a `format_ms` jednotně převádějí na hodnotu v milisekundách s jednou desetinnou místou (např. `ms=0.3`, `ms=12.0`).
- **Podpora dvou formátů**: K dispozici jsou lidsky čitelný formát `Text` (`INFO  [http] method=GET path=/health status=200 ok=true ms=0.4`) i jednořádkový formát `Json` (`{"ts":...,"level":"info","scope":"http",...,"ms":0.4}`).
- **Úrovně rozsahu a prahy pro pomalé operace**: Podporuje se globální `Level` (`Debug` / `Info` / `Warn` / `Error` / `Off`), řízení podle rozsahu pomocí `set_scope_level` i nastavení pomocí `set_slow_ms` nebo environmentálních proměnných (`LOG_LEVEL`, `LOG_FORMAT`, `LOG_MAX_LEN`, `LOG_SLOW_MS`, `LOG_HTTP_SLOW_MS`, `LOG_RPC_SLOW_MS`, `LOG_PG_SLOW_MS`, `LOG_VK_SLOW_MS`).
- **Automatické zaznamenávání napříč celým řetězcem**:
  - **HTTP**: `@mw.TraceLog::with_log()` automaticky zaznamenává metodu požadavku `[http]` (`GET`/`PUT`/`POST` atd.), cestu, řetězec dotazu, stavový kód, `ok`, IP adresu klienta a dobu `ms`.
  - **`hix` RPC**: `@core.RpcConfig::default().with_log()` spolu s `hix/gen` automaticky zaznamenává název funkce `[rpc]`, ID volání, dekodovaná vstupní data požadavku (`#derive(Debug)`), stav odpovědi a stavový kód, oborové chyby, `ok` a dobu `ms`.
  - **PostgreSQL**: `@pg` automaticky zaznamenává uzel `[pg]`, název databáze, SQL, seznam parametrů, `ok`, chyby a dobu `ms`.
  - **Valkey**: `@vk` automaticky zaznamenává uzel `[vk]`, souhrn příkazu nebo pipeline, parametry (hesla v `AUTH` a `HELLO ... AUTH` se automaticky maskují jako `"***"`), `ok`, chyby a dobu `ms`.

## Rychlý start

```moonbit
// Inicializace kódu (výchozí úroveň je Off, aby nebyly ovlivněny testy a benchmarky)
@log.setup(level=Info, format=Text)
@log.set_slow_ms("pg", 50.0)

// Nebo inicializace z environmentálních proměnných (např. LOG_LEVEL=info LOG_FORMAT=json)
@log.init_from_env(key => @env.get_env_var(key))
@log.set_clock(@exec.now_ms)
```
