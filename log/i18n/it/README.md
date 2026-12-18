# log

Libreria di log strutturati multipiattaforma (supporta `native`, `wasm`, `wasm-gc`, `js`), zero dipendenze da pacchetti interni, le durate sono espresse in millisecondi con una cifra decimale (es. `ms=0.3`), con supporto per il filtraggio per scope di modulo, escalation automatica degli allarmi per richieste lente / query lente e integrazione senza cuciture con HTTP, `hix` RPC, PostgreSQL e Valkey.

## Funzionalità principali

- **Output sicuro multipiattaforma**: `native`/`js` scrivono di default su standard output, `wasm`/`wasm-gc` utilizzano un'implementazione vuota di default (per evitare l'introduzione dell'import `spectest`); su Cloudflare Workers, [hio/cf](https://github.com/anydb-run/api/tree/main/hio/cf) monta automaticamente i metodi host `console.debug`/`log`/`warn`/`error`.
- **Formato unificato del tempo di esecuzione (ms, una cifra decimale)**: tramite `@exec.now_us()` e `@log.us_to_ms(...)` si raccoglie il tempo monotono a livello di microsecondi, che `@log.ms` e `format_ms` rendono uniformemente come valori in millisecondi con una cifra decimale (es. `ms=0.3`, `ms=12.0`).
- **Supporto per due formati**: supporta il formato `Text` leggibile dall'utente (`INFO  [http] method=GET path=/health status=200 ok=true ms=0.4`) e il formato `Json` in riga singola (`{"ts":...,"level":"info","scope":"http",...,"ms":0.4}`).
- **Livello di scope e soglia di lentezza**: supporta il `Level` globale (`Debug` / `Info` / `Warn` / `Error` / `Off`), il controllo per-scope tramite `set_scope_level`, nonché la configurazione tramite `set_slow_ms` o variabili d'ambiente (`LOG_LEVEL`, `LOG_FORMAT`, `LOG_MAX_LEN`, `LOG_SLOW_MS`, `LOG_HTTP_SLOW_MS`, `LOG_RPC_SLOW_MS`, `LOG_PG_SLOW_MS`, `LOG_VK_SLOW_MS`).
- **Punti di tracciamento automatici sull'intera catena**:
  - **HTTP**: `@mw.TraceLog::with_log()` registra automaticamente il metodo della richiesta `[http]` (`GET`/`PUT`/`POST` ecc.), il percorso, la query string, il codice di stato, `ok`, l'IP del client e il tempo di esecuzione `ms`.
  - **`hix` RPC**: `@core.RpcConfig::default().with_log()` in abbinamento a `hix/gen` registra automaticamente `[rpc]` il nome della funzione, l'ID di chiamata, i parametri della richiesta decodificati (`#derive(Debug)`), lo stato e il codice di stato della risposta, gli errori di business, `ok` e il tempo di esecuzione `ms`.
  - **PostgreSQL**: `@pg` registra automaticamente `[pg]` il nodo, il nome del database, l'SQL, l'elenco dei parametri, `ok`, gli errori e il tempo di esecuzione `ms`.
  - **Valkey**: `@vk` registra automaticamente `[vk]` il nodo, il riepilogo del comando o della pipeline, i parametri (le password per `AUTH` e `HELLO ... AUTH` vengono automaticamente mascherate con `"***"`), `ok`, gli errori e il tempo di esecuzione `ms`.

## Inizio rapido

```moonbit
// Inizializzazione tramite codice (livello predefinito Off, per non influenzare test e benchmark)
@log.setup(level=Info, format=Text)
@log.set_slow_ms("pg", 50.0)

// Oppure inizializzazione da variabili di ambiente (ad es. LOG_LEVEL=info LOG_FORMAT=json)
@log.init_from_env(key => @env.get_env_var(key))
@log.set_clock(@exec.now_ms)
```
