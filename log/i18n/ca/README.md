# log

Biblioteca de logs estructurats multiplataforma (compatible amb `native`, `wasm`, `wasm-gc` i `js`), sense dependències internes, que unifica el temps en mil·lisegons amb una xifra decimal (per exemple, `ms=0.3`), permet filtrar per àmbit de mòdul, activa l'escalament automàtic d'alertes per a peticions o consultes lentes i s'integra de manera transparent amb HTTP, `hix` RPC, PostgreSQL i Valkey.

## Funcionalitats principals

- **Sortida segura multiplataforma**: `native`/`js` escriuen per defecte a la sortida estàndard, mentre que `wasm`/`wasm-gc` utilitzen per defecte una implementació buida (per evitar importar `spectest`); a Cloudflare Workers, [hio/cf](https://github.com/anydb-run/api/tree/main/hio/cf) enllaça automàticament els mètodes `console.debug`/`log`/`warn`/`error` del host.
- **Format unificat del temps (ms, amb una xifra decimal)**: mitjançant `@exec.now_us()` i `@log.us_to_ms(...)` es recopila el temps monotònic a nivell de microsegons, i `@log.ms` i `format_ms` el renderitzen de manera unificada en mil·lisegons amb una xifra decimal (per exemple, `ms=0.3` o `ms=12.0`).
- **Compatibilitat amb dos formats**: admet el format llegible per a humans `Text` (`INFO  [http] method=GET path=/health status=200 ok=true ms=0.4`) i el format d'una sola línia `Json` (`{"ts":...,"level":"info","scope":"http",...,"ms":0.4}`).
- **Nivells d'àmbit i llindars de lentitud**: admet un `Level` global (`Debug` / `Info` / `Warn` / `Error` / `Off`), control per àmbit mitjançant `set_scope_level` i configuració de `set_slow_ms` o mitjançant variables d'entorn (`LOG_LEVEL`, `LOG_FORMAT`, `LOG_MAX_LEN`, `LOG_SLOW_MS`, `LOG_HTTP_SLOW_MS`, `LOG_RPC_SLOW_MS`, `LOG_PG_SLOW_MS`, `LOG_VK_SLOW_MS`).
- **Puntualització automàtica de tota la cadena**:
  - **HTTP**: `@mw.TraceLog::with_log()` registra automàticament el mètode de la petició `[http]` (`GET`/`PUT`/`POST`, etc.), la ruta, la cadena de consulta, el codi d'estat, `ok`, la IP del client i el temps `ms`.
  - **`hix` RPC**: `@core.RpcConfig::default().with_log()`, combinat amb `hix/gen`, registra automàticament el nom de la funció `[rpc]`, l'ID de la crida, els paràmetres de la petició deserialitzats (`#derive(Debug)`), l'estat i el codi de resposta, els errors de negoci, `ok` i el temps `ms`.
  - **PostgreSQL**: `@pg` registra automàticament el node `[pg]`, el nom de la base de dades, l'SQL, la llista de paràmetres, `ok`, els errors i el temps `ms`.
  - **Valkey**: `@vk` registra automàticament el node `[vk]`, el resum del comandament o del pipeline, els paràmetres (les contrasenyes d'`AUTH` i `HELLO ... AUTH` es masquen automàticament com a `"***"`), `ok`, els errors i el temps `ms`.

## Inici ràpid

```moonbit
// Inicialització del codi (el nivell predeterminat és Off, per no afectar les proves i els benchmarks)
@log.setup(level=Info, format=Text)
@log.set_slow_ms("pg", 50.0)

// O inicialització a partir de variables d'entorn (per exemple, LOG_LEVEL=info LOG_FORMAT=json)
@log.init_from_env(key => @env.get_env_var(key))
@log.set_clock(@exec.now_ms)
```
