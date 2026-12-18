# log

Plattformübergreifende Bibliothek für strukturiertes Logging (unterstützt `native`, `wasm`, `wasm-gc`, `js`), ohne interne Paketabhängigkeiten, mit einheitlicher Angabe der Dauer in Millisekunden mit einer Nachkommastelle (z. B. `ms=0.3`), Filterung nach Modul-Scopes, automatischer Eskalation zu Warnungen bei langsamen Requests/Abfragen sowie nahtloser Integration mit HTTP, `hix` RPC, PostgreSQL und Valkey.

## Kernfunktionen

- **Plattformübergreifend sichere Ausgabe**: `native`/`js` schreiben standardmäßig auf die Standardausgabe, `wasm`/`wasm-gc` verwenden standardmäßig eine leere Implementierung (um den Import von `spectest` zu vermeiden); unter Cloudflare Workers werden die Host-Funktionen `console.debug`/`log`/`warn`/`error` automatisch durch [hio/cf](https://github.com/anydb-run/api/tree/main/hio/cf) eingebunden.
- **Einheitliches Format für Dauern (ms, eine Nachkommastelle)**: Mithilfe von `@exec.now_us()` und `@log.us_to_ms(...)` wird die monotone Dauer mit Mikrosekundenauflösung erfasst und von `@log.ms` sowie `format_ms` einheitlich als Millisekundenwert mit einer Nachkommastelle ausgegeben (z. B. `ms=0.3`, `ms=12.0`).
- **Unterstützung zweier Formate**: menschenlesbares `Text` (`INFO  [http] method=GET path=/health status=200 ok=true ms=0.4`) und einzeiliges `Json` (`{"ts":...,"level":"info","scope":"http",...,"ms":0.4}`).
- **Scope-Level und Schwellenwerte für langsame Vorgänge**: Unterstützt werden ein globales `Level` (`Debug` / `Info` / `Warn` / `Error` / `Off`), die Steuerung pro Scope über `set_scope_level` sowie die Konfiguration über `set_slow_ms` oder Umgebungsvariablen (`LOG_LEVEL`, `LOG_FORMAT`, `LOG_MAX_LEN`, `LOG_SLOW_MS`, `LOG_HTTP_SLOW_MS`, `LOG_RPC_SLOW_MS`, `LOG_PG_SLOW_MS`, `LOG_VK_SLOW_MS`).
- **Automatische Instrumentierung über die gesamte Aufrufkette**:
  - **HTTP**: `@mw.TraceLog::with_log()` protokolliert automatisch für `[http]` die Request-Methode (`GET`/`PUT`/`POST` usw.), den Pfad, den Query-String, den Statuscode, `ok`, die Client-IP und die Dauer `ms`.
  - **`hix` RPC**: `@core.RpcConfig::default().with_log()` protokolliert zusammen mit `hix/gen` automatisch für `[rpc]` Funktionsname, Aufruf-ID, dekodierte Request-Parameter (`#derive(Debug)`), Antwortstatus und Statuscode, fachliche Fehler, `ok` und die Dauer `ms`.
  - **PostgreSQL**: `@pg` protokolliert automatisch für `[pg]` Knoten, Datenbankname, SQL, Parameterliste, `ok`, Fehler und die Dauer `ms`.
  - **Valkey**: `@vk` protokolliert automatisch für `[vk]` Knoten, Befehls- oder Pipeline-Zusammenfassung, Parameter (Passwörter bei `AUTH` und `HELLO ... AUTH` werden automatisch zu `"***"` maskiert), `ok`, Fehler und die Dauer `ms`.

## Schnelleinstieg

```moonbit
// Initialisierung im Code (Standard-Level ist Off, um Tests und Benchmarks nicht zu beeinträchtigen)
@log.setup(level=Info, format=Text)
@log.set_slow_ms("pg", 50.0)

// oder Initialisierung aus Umgebungsvariablen (z. B. LOG_LEVEL=info LOG_FORMAT=json)
@log.init_from_env(key => @env.get_env_var(key))
@log.set_clock(@exec.now_ms)
```
