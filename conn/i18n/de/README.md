# conn

Eine für PostgreSQL und Valkey gemeinsame, zugrunde liegende Verbindungs-Engine, die voll-duplexe Leader-Follower-Pipelines mit Mikro-Batch-Koaleszenz, einen per Schlüssel nur einmalig aufbauenden Verbindungs-Cache-Pool sowie einen semaphorisch begrenzten Verbindungs-Pool bereitstellt.

Voll-duplex-Socket-Lese- und -Schreibvorgänge, asynchrones Zusammenführen von Schreibvorgängen, Stapel-Flushing über `@rt.pause()`, Dekodierung und Verteilung von Leader-Follower-Antworten, gleichzeitiges Abbrechen und Überspringen sowie exklusives Transaktions-Gating werden in einem einzigen Paket gebündelt, sodass Clients der oberen Protokollebene sich auf Frame-Analyse und semantische Ebene konzentrieren können. Der zugrunde liegende gleitende Streaming-Lese-Puffer `ReadBuf` befindet sich unter [buf](https://github.com/anydb-run/api/tree/main/buf).

## Anwendungsbeispiel

In `moon.pkg` einbinden:

```moonbit
import {
  "anydb/api/conn",
}
```

Aufbau einer universellen Vollduplex-Pipeline auf Basis der Transportschicht und des Protokoll-Codec-Adapters, mit Wiederverwendung von Verbindungen im Verbindungspool nach Knotenadresse:

```moonbit
// Anpassen des Protokolls für Anfrage- und Antwort-Frame-Streams über den Codec
let pipe = @conn.Pipeline(
  transport,
  codec,
  closed_error=() => ClosedErr,
  map_net_error=err => TransportErr(err.message()),
)

// Vollduplex-Parallel-Ausführung, interne automatische Mikro-Batch-Zusammenführung benachbarter Write-Vorgänge
let reply = pipe.execute(wire_bytes, req)

// Verbindungen nach Adresse zwischenspeichern, gleichzeitige Erstverbindungen automatisch single-flight zusammenführen
let pool = @conn.Pool(
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  closed_error=() => ClosedErr,
)
let client = pool.acquire("127.0.0.1:6379", () => connect_node())
```

## Design und Leistung

- Mikro-Batch-Write-Zusammenführung: Unter der Write-Exklusionssperre werden ausstehende Frames zwischengespeichert und mit `@rt.pause()` der aktuelle Microtask-Scheduling-Slice abgeben, sodass Nachrichten, die von parallel in derselben Runde ausgeführten Koroutinen übermittelt wurden, zu einem einzelnen Write-Vorgang zusammengeführt werden. Die Obergrenze wird durch `WRITE_COALESCE_LIMIT` begrenzt, was Systemaufrufe und Round-Trips mit der Edge-Runtime reduziert
- Leader-Follower-Lesekonvergenz: Zu jedem Zeitpunkt liest ausschließlich eine Lead-Koroutine den Transport-Stream und leitet die Daten nacheinander an die anstehende Anfrage an der Queue-Spitze weiter oder überspringt bereits abgebrochene Anfragen. Vor Abschluss oder Beendigung wird die nächste wartende Koroutine geweckt, um parallelen Lesekonkurrenz und Pipeline-Fehlausrichtungen zu vermeiden
- Exklusive Transaktionssteuerung: `with_exclusive` blockiert nachfolgende reguläre Parallelanfragen, bis die Transaktion oder der Batch-Vorgang abgeschlossen ist, und verhindert so, dass Schreibvorgänge anderer Koroutinen in den Transaktionsstrom eingemischt werden

## Schnittstellenbeschreibung

### Protokolladapter und Vollduplex-Pipeline

- `Codec[Req, Resp]` und `StepResult[Resp]`: Über `feed`, `step` und `on_fatal` werden chunkweise Binäreingaben von der Bestimmung des Anfrageabschlusses entkoppelt; `StepResult` umfasst `NeedMore`, `Done(Resp)` und `Failed(Error)`
- `Pipeline(transport, codec, closed_error~, map_net_error~, coalesce_limit?)`: Erzeugt eine Vollduplex-Verbindungspipeline
- `execute(wire, req, timeout_ms?, bypass_tx_gate?)` / `execute_with(encode_into, req, timeout_ms?, bypass_tx_gate?, on_flushed?)`: Reicht ein Byte-Slice ein oder schreibt direkt in den gemeinsamen `@buf.ByteBuf` und wartet auf die Antwort
- `with_exclusive(f)` / `pump_once()` / `wait_tx_idle(timeout_ms?)`: Exklusive Transaktionssteuerung, schrittweises Pumpen von Push-Frames sowie Warten auf Leerlauf der Write-Warteschlange
- `auto_pipeline_enabled()` / `flush_count()` / `inflight_length()` / `is_idle()` / `is_closed()` / `fail_all(err)` / `transport()`: Pipeline-Zustandsabfrage und Fehlerkonvergenz

### Verbindungspool und Fehlerklassifizierung

- `Pool(is_closed~, close_conn~, closed_error~)`: Verbindungspool mit Single-Flight-Wiederverwendung nach Schlüssel; stellt `acquire(key, open)`, `get_if_live(key)`, `invalidate(key)`, `close_all()`, `is_closed()` und `length()` bereit
- `BoundedPool(max_size?, acquire_timeout_ms?, open~, is_healthy~, close_conn~, closed_error~, timeout_error?)`: Semaphore-basierter, begrenzter Verbindungspool zum Ausleihen und Zurückgeben, mit Unterstützung für Rückgabe- und Gesundheitsprüfungen sowie `with_conn(f)`, `idle_count()`, `total_count()`, `is_closed()` und `close()`
- `classify_error(err)` und `ErrKind` (`Closed`, `Timeout`, `Transport(String)`, `Other`): Klassifiziert Low-Level-Fehler in einheitliche Fehlerkategorien

Quellcode und Tests finden Sie unter [conn](https://github.com/anydb-run/api/tree/main/conn).
