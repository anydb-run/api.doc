# pg

Asynchroner PostgreSQL-Client in reiner MoonBit-Implementierung, auf einer geteilten Pipeline und Transportebene basierend, mit Unterstützung für Native- und Cloudflare-Workers-`cloudflare:sockets`-Wasm-GC-Targets.

Unterstützt SCRAM-SHA-256/MD5/Plain-Text-Authentifizierung, Direct TLS und StartTLS-Upgrades, konkurrierende Pipeline-Anfragen, `with_tx`-exklusive Transaktionen mit automatischem Rollback, kapazitätsbegrenzten PreparedStatement-Cache auf Basis von `@lru.Lru`, Precompile-Merging bei Cache-Verfehlungen in einem Single Round-Trip, `LISTEN`/`NOTIFY`-asynchrone Benachrichtigungskanäle, begrenzten Connection-Pool (`Pool`) sowie Multi-Peer-Failover und hedgierte Verbindungsaufnahme (`PeerClient` und `ReadOnly`).

## Verwendung

In `moon.pkg` einbinden:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

Einzelinstanz-PostgreSQL über eine Verbindungszeichenkette verbinden und konkurrierende Abfragen sowie Transaktionen ausführen:

```moonbit
// Konfiguration über eine URI aufbauen und mit with_client das Schließen automatisch verwalten
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // Konkurrierende Pipeline-Wiederverwendung und PreparedStatement-Cache-Treffer innerhalb derselben Verbindung
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // Exklusive Transaktion: Bei Fehlerwurf oder asynchroner Abbrechung wird per protect_from_cancel ein ROLLBACK gesendet
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

High-Availability-Routing und Read-Only-Neuversuche für Multi-Peer-PostgreSQL-Knoten aktivieren:

```moonbit
// Parsing von durch Kommas getrennten Multi-Knoten-Verbindungszeichenketten und hedgierte Verbindungsaufnahme
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // read_only() kapselt die Executor-Schnittstelle; bei Transportabbruch wird auf einen anderen Knoten umgeschaltet und sicher neu versucht
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // Schreibabfragen werden nach einem Verbindungsabbruch nicht stillschweigend erneut ausgeführt
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## Performance-Optimierungen

- Geteilte [conn](https://github.com/anydb-run/api/tree/main/conn) `Pipeline` mit Full-Duplex-Micro-Batch-Koaleszenz (`auto_pipeline` standardmäßig aktiviert, anpassbar oder deaktivierbar über `auto_pipeline` und `auto_pipeline_limit`): Koncurrente Anfragen auf derselben Verbindung werden per Scheduler-Slice-Micro-Batch-Schreibkoaleszenz zusammengefasst und gesendet; Antworten werden in den Leader-Follower-Lese-Coroutinen in linearer Reihenfolge zurückgeführt
- Out-of-Band-Abbruch und Observierbarkeit: `Client` erfasst `BackendKeyData` in der Handshake-Phase, kann über `cancel_query()` einen `CancelRequest` senden, um langsame Serverabfragen abzubrechen, und unterstützt `cancel_on_timeout` für zeitgesteuerten Abbruch sowie `on_query`-Hooks zur Aufzeichnung der SQL-Dauer
- `COPY`-Streaming-Import/-Export: Unterstützt `copy_in`-Batch-Schreiben und `copy_out`-rahmenweise Callback-Ausgabe über exklusiv synchronisierte Kanäle, kombiniert mit dem begrenzten Verbindungspool `Pool` zur Isolation paralleler Transaktionen
- `@lru.Lru`-Cache für Prepared Statements, Binärdecodierung von Ergebnis-Spalten und Single-Flight-Entduplizierung: Isomorphe SQL-Anfragen werden nach Parameter-OID als Shards für Prepared-Statement-Handles gecacht; bei der ersten Eintrag-Erzeugung wird `result_formats` basierend auf `@pg_proto.supports_binary_result` vorberechnet – bei Cache-Hit werden für Spalten mit nativer Binärcode-Fähigkeit binäre Ergebnisformate angefordert, während für benutzerdefinierte `type_map`- oder Datums-/Zeit-Spalten Textformat beibehalten wird; bei parallelem Cold-Start identischer SQL-Anfragen werden Prepared-Requests über `@rt.Waiter` zusammengeführt; bei Cache-Eviction wird die `Close(S)`-Meldung in den einzelnen Round-Trip des neuen Statements gebündelt
- Transaktionsstatus-Schutz: Verhindert das Senden von nacktem `BEGIN`, `COMMIT`, `ROLLBACK` außerhalb von `with_tx`; bei einer Exception innerhalb von `with_tx` oder einer externen `@rt.race`-Absage wird in einem nicht abbrechbaren Bereich `ROLLBACK` gesendet

## Schnittstellenbeschreibung

### Konfiguration und Standalone-Client

- `Config::from_url(url)`: Parseung von `postgres://` / `postgresql://`-Verbindungszeichenfolgen, unterstützt `sslmode` (`prefer` / `allow` setzen `tls_optional`, bei serverseitiger TLS-Verweigerung Fallback auf Klartext; `require` / `verify-*` erfordern TLS), `sslrootcert`, `sslnegotiation=direct`, `application_name`, `connect_timeout` und `auto_pipeline`; `Config` unterstützt zusätzlich `cancel_on_timeout`, `on_query`, `query_timeout_ms`, `stmt_cache_capacity` und `dialer`
- `Client`: Verbindungsobjekt mit den Methoden `connect(conf)`, `connect_with(tr, conf)`, `with_client(conf, f)`, `query`, `query_one`, `query_scalar`, `exec`, `simple_query`, `with_tx`, `ping()`, `copy_in`, `copy_out`, `backend_key`, `cancel_query`, `auto_pipeline_enabled`, `flush_count`, `is_idle()`, `is_closed()`, `in_transaction()`, `transaction_status()`, `server_parameter(name)`, `next_notification()`, `try_next_notification()`, `take_notices()`, `set_type_decoder`, `close()` und `close_graceful()`.
- `Notification`: Struktur für asynchrone Benachrichtigungen, die `pid`, `channel` und `payload` enthält
- `Pool` / `PoolConfig` / `with_pool(conf, f)`: Auf Semaphoren basierender, begrenzter asynchroner Verbindungspool, der `with_conn`, `with_tx`, `idle_count()`, `total_count()`, `is_closed()`, `close()` unterstützt und `Executor` implementiert
- `Executor`, `Tx`, `QueryResult`, `Row`: Die Implementierung von `Executor` muss lediglich `query` und `simple_query` bereitstellen; `query_one` und `exec` bieten auf Basis von `query` Standardimplementierungen

### Hochverfügbare Peer-Clients und Fehlertypen

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`: Über `node : Config` wird die Konfigurationsvorlage eines einzelnen Knotens wiederverwendet und in Kombination mit der Peer-Node-Menge sowie Backoff- und Hedging-Parametern vom [peer](https://github.com/anydb-run/api/tree/main/peer) gesteuert
- `PeerClient`: `connect(conf)`, `with_peer(conf, f)`, `read_only()`, `exec`, `query`, `query_one`, `query_scalar`, `simple_query`, `with_tx`, `ping()`, `active_peer()`, `is_closed()`, `reconnect()`, `close()`
- `ReadOnly`: Implementiert `Executor` für Read-Only-Routings und stellt `query_scalar` bereit, damit die Repository-Logik zwischen Peer-Replicas oder derselben Primärinstanz wechseln kann
- `PgError`: `Transport(String)`, `Protocol(String)`, `Auth(String)`, `Server(@pg_proto.ServerError)`, `Decode(String)`, `Timeout`, `Closed`; bietet die Methoden `is_transport()` und `message()`

Die Kodierung und Dekodierung des zugrunde liegenden Protokolls ist in [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto) zu finden.

## Lokale Container-Tests

Das Verzeichnis enthält eine PostgreSQL-Testumgebung mit zwei Knoten und SCRAM-SHA-256; siehe [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml). Setzen Sie `ANYDB_LIVE_DOCKER=1` und führen Sie `moon test --target native pg` aus, um End-to-End-Integrationstests mit einer echten Datenbank durchzuführen.
