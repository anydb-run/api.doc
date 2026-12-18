# log

'n Platformoorskrydende gestruktureerde logboekbibliotheek (ondersteun `native`, `wasm`, `wasm-gc` en `js`), sonder interne pakketafhanklikhede; alle tydmatinge word eenvormig in millisekondes aangegee met een desimale syfer (bv. `ms=0.3`), ondersteun filtering volgens module-omvang, outomatiese waarskuwingopgradering vir stadige versoeke/queries, en naatlose integrasie met HTTP, `hix`-RPC, PostgreSQL en Valkey.

## Kernkenmerke

- **Platformoorskrydende veilige uitvoer**: `native`/`js` voer standaard na standaarduitvoer uit, terwyl `wasm`/`wasm-gc` standaard 'n leë implementering gebruik (om die invoer van `spectest` te vermy); onder Cloudflare Workers word die gasheer se `console.debug`/`log`/`warn`/`error` outomaties deur [hio/cf](https://github.com/anydb-run/api/tree/main/hio/cf) gekoppel.
- **Eenvormige tydmatingformaat (ms, met een desimale syfer)**: Met behulp van `@exec.now_us()` en `@log.us_to_ms(...)` word monotoon tydmatinge op mikrosekondevlak aangeteken; `@log.ms` en `format_ms` lewer dit eenvormig as millisekondevaleure met een desimale syfer (bv. `ms=0.3` en `ms=12.0`).
- **Ondersteuning vir twee formate**: Ondersteun mensleesbare `Text` (`INFO  [http] method=GET path=/health status=200 ok=true ms=0.4`) en eenreëlige `Json` (`{"ts":...,"level":"info","scope":"http",...,"ms":0.4}`).
- **Omvangvlakke en stadige-drempels**: Ondersteun 'n globale `Level` (`Debug` / `Info` / `Warn` / `Error` / `Off`), domeinspesifieke beheer met `set_scope_level`, asook `set_slow_ms` of omgewingsvariabelekonfigurasie (`LOG_LEVEL`, `LOG_FORMAT`, `LOG_MAX_LEN`, `LOG_SLOW_MS`, `LOG_HTTP_SLOW_MS`, `LOG_RPC_SLOW_MS`, `LOG_PG_SLOW_MS`, `LOG_VK_SLOW_MS`).
- **Outomatiese merking oor die hele verbindingsketting**:
  - **HTTP**: `@mw.TraceLog::with_log()` teken outomaties die `[http]`-versoekmetode (`GET`/`PUT`/`POST` ens.), pad, navra
  - **`hix` RPC**：`@core.RpcConfig::default().with_log()` saam met `hix/gen` teken outomaties die `[rpc]`-funksienaam, oproep-ID, ontsleutelde versoekparameters (`#derive(Debug)`), responsstatus en -kode, sakefoute, `ok` en verwerkingstyd in `ms` aan.
  - **PostgreSQL**：`@pg` teken outomaties die `[pg]`-knooppunt, databasenaam, SQL, parameterlys, `ok`, foute en verwerkingstyd in `ms` aan.
  - **Valkey**：`@vk` teken outomaties die `[vk]`-knooppunt, opdrag- of pyplynopsomming, parameters (wagwoorde vir `AUTH` en `HELLO ... AUTH` word outomaties na `"***"` ontsensitiseer), `ok`, foute en verwerkingstyd in `ms` aan.

## Vinnige begin

```moonbit
// Kode-inisialisering (standaardvlak is Off, om invloed op toetse en baselines te vermy)
@log.setup(level=Info, format=Text)
@log.set_slow_ms("pg", 50.0)

// of inisialiseer vanuit omgewingsvariabels (byvoorbeeld LOG_LEVEL=info LOG_FORMAT=json)
@log.init_from_env(key => @env.get_env_var(key))
@log.set_clock(@exec.now_ms)
```
