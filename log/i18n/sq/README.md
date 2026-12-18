# log

Bibliotekë ndër-platformore për regjistrim të strukturuar (me mbështetje për `native`, `wasm`, `wasm-gc` dhe `js`), pa asnjë varësi nga paketat e brendshme, me kohëzgjatjet e shprehura uniformisht në milisekonda dhe me një shifër pas presjes (p.sh. `ms=0.3`). Mbështet filtrimin sipas fushëveprimit të modulit, kalimin automatik të kërkesave/pyetjeve të ngadalta në paralajmërime dhe integrimin pa probleme me HTTP, `hix` RPC, PostgreSQL dhe Valkey.

## Veçori kryesore

- **Dalje e sigurt ndër-platformore**: `native`/`js` shkruajnë si parazgjedhje në daljen standarde, ndërsa `wasm`/`wasm-gc` kanë si parazgjedhje një implementim të zbrazët (për të shmangur futjen e importeve `spectest`); në Cloudflare Workers, [hio/cf](https://github.com/anydb-run/api/tree/main/hio/cf) lidh automatikisht `console.debug`/`log`/`warn`/`error` të hostit.
- **Format i unifikuar i kohëzgjatjes (ms, me një shifër pas presjes)**: `@exec.now_us()` dhe `@log.us_to_ms(...)` përdoren për të matur kohëzgjatje monotone me rezolucion mikrosekondash, ndërsa `@log.ms` dhe `format_ms` i paraqesin uniformisht si vlera në milisekonda me një shifër pas presjes (p.sh. `ms=0.3`, `ms=12.0`).
- **Mbështetje për dy formate**: mbështet `Text` të lexueshëm nga njeriu (`INFO  [http] method=GET path=/health status=200 ok=true ms=0.4`) dhe `Json` në një rresht të vetëm (`{"ts":...,"level":"info","scope":"http",...,"ms":0.4}`).
- **Nivelet e fushëveprimit dhe pragjet e ngadalësisë**: mbështet `Level` global (`Debug` / `Info` / `Warn` / `Error` / `Off`), kontroll sipas fushëveprimit përmes `set_scope_level`, si dhe konfigurim përmes `set_slow_ms` ose variablave të mjedisit (`LOG_LEVEL`, `LOG_FORMAT`, `LOG_MAX_LEN`, `LOG_SLOW_MS`, `LOG_HTTP_SLOW_MS`, `LOG_RPC_SLOW_MS`, `LOG_PG_SLOW_MS`, `LOG_VK_SLOW_MS`).
- **Instrumentim automatik i gjithë zinxhirit**:
  - **HTTP**：`@mw.TraceLog::with_log()` regjistron automatikisht metodën e kërkesës `[http]`（`GET`/`PUT`/`POST` etj.）、shtegun, vargun e kërkesës, kodin e statusit, `ok`, IP-në e klientit dhe kohën e shpenzuar `ms`。
  - **`hix` RPC**：`@core.RpcConfig::default().with_log()` së bashku me `hix/gen` regjistron automatikisht emrin e funksionit `[rpc]`, ID-në e thirrjes, parametrat e kërkesës të dekoduar（`#derive(Debug)`）, statusin e përgjigjes dhe kodin e statusit, gabimet e biznesit, `ok` dhe kohën e shpenzuar `ms`。
  - **PostgreSQL**：`@pg` regjistron automatikisht nyjen `[pg]`, emrin e bazës së të dhënave, SQL-in, listën e parametrave, `ok`, gabimin dhe kohën e shpenzuar `ms`。
  - **Valkey**：`@vk` regjistron automatikisht nyjen `[vk]`, përmbledhjen e komandës ose të kanalit të komandave, parametrat（fjalëkalimet e `AUTH` dhe `HELLO ... AUTH` maskohen automatikisht si `"***"`）, `ok`, gabimin dhe kohën e shpenzuar `ms`。

## Fillimi i shpejtë

```moonbit
// Inicializimi i kodit（niveli parazgjedhur është Off, për të shmangur ndikimin te testet dhe benchmark-et）
@log.setup(level=Info, format=Text)
@log.set_slow_ms("pg", 50.0)

// Ose inicializimi nga variablat e ambientit（p.sh. LOG_LEVEL=info LOG_FORMAT=json）
@log.init_from_env(key => @env.get_env_var(key))
@log.set_clock(@exec.now_ms)
```
