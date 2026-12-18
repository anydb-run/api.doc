# log

Multiplatformová štruktúrovaná knižnica denníkov (s podporou `native`, `wasm`, `wasm-gc` a `js`), bez závislostí od interných balíkov. Časové náklady sa jednotne uvádzajú v milisekundách s jednou desatinnou číslicou (napr. `ms=0.3`), podporuje sa filtrovanie podľa rozsahu modulu, automatické zvýšenie úrovne upozornení pri pomalých požiadavkách/dopytoch a bezproblémová integrácia s HTTP, `hix` RPC, PostgreSQL a Valkey.

## Hlavné funkcie

- **Bezpečný výstup naprieč platformami**: `native`/`js` predvolene vypisujú do štandardného výstupu, `wasm`/`wasm-gc` predvolene používajú prázdnu implementáciu (aby sa zabránilo importu `spectest`); v prostredí Cloudflare Workers hostiteľské `console.debug`/`log`/`warn`/`error` automaticky pripája [hio/cf](https://github.com/anydb-run/api/tree/main/hio/cf).
- **Jednotný formát časových nákladov (ms, s jednou desatinnou číslicou)**: Pomocou `@exec.now_us()` a `@log.us_to_ms(...)` sa zaznamenávajú monotónne časové náklady na úrovni mikrosekúnd a `@log.ms` spolu s `format_ms` ich jednotne prevádzajú na hodnoty v milisekundách s jednou desatinnou číslicou (napr. `ms=0.3`, `ms=12.0`).
- **Podpora dvoch formátov**: Podporuje sa ľahko čitateľný formát `Text` (`INFO  [http] method=GET path=/health status=200 ok=true ms=0.4`) a jednoriadkový formát `Json` ({"ts":...,"level":"info","scope":"http",...,"ms":0.4}).
- **Úroveň rozsahu a prahové hodnoty pre pomalé operácie**: Podporuje sa globálna `Level` (`Debug` / `Info` / `Warn` / `Error` / `Off`), ovládanie podľa rozsahu pomocou `set_scope_level` a nastavenie pomocou `set_slow_ms` alebo environmentálnych premenných (`LOG_LEVEL`, `LOG_FORMAT`, `LOG_MAX_LEN`, `LOG_SLOW_MS`, `LOG_HTTP_SLOW_MS`, `LOG_RPC_SLOW_MS`, `LOG_PG_SLOW_MS`, `LOG_VK_SLOW_MS`).
- **Automatické zaznamenávanie naprieč celým reťazcom**:
  - **HTTP**: `@mw.TraceLog::with_log()` automaticky zaznamenáva metódu požiadavky `[http]` (`GET`/`PUT`/`POST` atď.), cestu, reťazec dotazu, kód stavu, hodnotu `ok`, IP adresu klienta a časové náklady `ms`.
  - **`hix` RPC**: `@core.RpcConfig::default().with_log()` spolu s `hix/gen` automaticky zaznamenáva názov funkcie `[rpc]`, ID volania, dekodované parametre požiadavky (`#derive(Debug)`), stav a kód stavu odpovede, obchodnú chybu, hodnotu `ok` a časové náklady `ms`.
  - **PostgreSQL**: `@pg` automaticky zaznamenáva uzol `[pg]`, názov databázy, SQL, zoznam parametrov, hodnotu `ok`, chybu a časové náklady `ms`.
  - **Valkey**: `@vk` automaticky zaznamenáva uzol `[vk]`, súhrn príkazu alebo potrubia, parametre (heslá v `AUTH` a `HELLO ... AUTH` sa automaticky maskujú ako `"***"`), hodnotu `ok`, chybu a časové náklady `ms`.

## Rýchly štart

```moonbit
// Inicializácia kódu (predvolená úroveň je Off, aby sa neovplyvňovali testy a benchmarky)
@log.setup(level=Info, format=Text)
@log.set_slow_ms("pg", 50.0)

// Alebo inicializácia z environmentálnych premenných (napr. LOG_LEVEL=info LOG_FORMAT=json)
@log.init_from_env(key => @env.get_env_var(key))
@log.set_clock(@exec.now_ms)
```
