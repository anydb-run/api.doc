# log

Bibliotecă de logare structurată multiplatformă (compatibilă cu `native`, `wasm`, `wasm-gc`, `js`), fără dependențe de pachete interne, cu durată raportată în milisecunde rotunjite la o zecimală (de ex. `ms=0.3`), suport pentru filtrare pe scoperă de modul și alertare automate pentru cereri/căutări lente, integrare transparentă cu HTTP, `hix` RPC, PostgreSQL și Valkey.

## Caracteristici principale

- **Ieșire sigură multiplatformă**: `native`/`js` scriu implicit în ieșirea standard, iar `wasm`/`wasm-gc` au o implementare goală implicită (pentru a evita importarea `spectest`); în Cloudflare Workers, [hio/cf](https://github.com/anydb-run/api/tree/main/hio/cf) montează automat `console.debug`/`log`/`warn`/`error` din gazdă.
- **Format unificat pentru durată (ms, cu o zecimală)**: Folosind `@exec.now_us()` și `@log.us_to_ms(...)`, se colectează durata monotonă la nivel de microsecundă, apoi `@log.ms` și `format_ms` o transformă uniform în valori de milisecunde rotunjite la o zecimală (de ex. `ms=0.3`, `ms=12.0`).
- **Suport pentru două formate**: Permite formatul lizibil pentru oameni `Text` (`INFO  [http] method=GET path=/health status=200 ok=true ms=0.4`) și formatul `Json` pe o singură linie (`{"ts":...,"level":"info","scope":"http",...,"ms":0.4}`).
- **Nivel de scoperă și praguri pentru întârzieri**: Suportă `Level` global (`Debug` / `Info` / `Warn` / `Error` / `Off`), control pe domenii prin `set_scope_level` și configurarea prin `set_slow_ms` sau variabile de mediu (`LOG_LEVEL`, `LOG_FORMAT`, `LOG_MAX_LEN`, `LOG_SLOW_MS`, `LOG_HTTP_SLOW_MS`, `LOG_RPC_SLOW_MS`, `LOG_PG_SLOW_MS`, `LOG_VK_SLOW_MS`).
- **Instrumentare automată end-to-end**:
  - **HTTP**: `@mw.TraceLog::with_log()` înregistrează automat metoda cererii `[http]` (`GET`/`PUT`/`POST` etc.), calea, șirul de interogare, codul de stare, `ok`, IP-ul clientului și durata `ms`.
  - **`hix` RPC**: `@core.RpcConfig::default().with_log()` împreună cu `hix/gen` înregistrează automat numele funcției `[rpc]`, ID-ul apelului, parametrii de cerere decodați (`#derive(Debug)`), starea și codul de răspuns, erorile de business, `ok` și durata `ms`.
  - **PostgreSQL**: `@pg` înregistrează automat nodul `[pg]`, numele bazei de date, SQL-ul, lista de parametri, `ok`, erorile și durata `ms`.
  - **Valkey**: `@vk` înregistrează automat nodul `[vk]`, comanda sau rezumatul pipeline-ului, parametrii (maschează automat parolele din `AUTH` și `HELLO ... AUTH` ca `"***"`), `ok`, erorile și durata `ms`.

## Începere rapidă

```moonbit
// Inițializarea codului (nivelul implicit este Off, pentru a nu afecta testele și benchmark-urile)
@log.setup(level=Info, format=Text)
@log.set_slow_ms("pg", 50.0)

// Sau inițializarea din variabilele de mediu (de ex. LOG_LEVEL=info LOG_FORMAT=json)
@log.init_from_env(key => @env.get_env_var(key))
@log.set_clock(@exec.now_ms)
```
