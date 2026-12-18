# pg

Un client PostgreSQL asincrono implementato interamente in MoonBit, basato su pipeline condivise e layer di trasporto, che supporta i target Wasm-GC di Native e Cloudflare Workers `cloudflare:sockets`.

Supporta l'autenticazione SCRAM-SHA-256 / MD5 / in chiaro, l'aggiornamento Direct TLS e StartTLS, le richieste pipeline concorrenti, le transazioni con rollback automatico esclusivo tramite `with_tx`, una cache di istruzioni precompilate a capacità fissa basata su `@lru.Lru`, la fusione in un singolo round-trip delle miss di cache per le istruzioni precompilate, i canali di notifica asincrona `LISTEN` / `NOTIFY`, un pool di connessioni a capacità limitata (`Pool`) e il failover e la creazione di connessioni di compensazione tra più peer (`PeerClient` e `ReadOnly`).

## Esempio di utilizzo

Da importare in `moon.pkg`:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

Connessione a un singolo PostgreSQL tramite stringa di connessione ed esecuzione di query e transazioni concorrenti:

```moonbit
// Costruire la configurazione tramite URI e delegarne la chiusura a with_client
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // Riutilizzo pipeline concorrente e hit della cache di istruzioni precompilate sulla stessa connessione
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // Transazione esclusiva: in caso di errore o annullamento asincrono, inviare ROLLBACK tramite protect_from_cancel
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

Abilitare il routing ad alta disponibilità e il retry per le operazioni di sola lettura su più nodi PostgreSQL peer:

```moonbit
// Supporto per l'analisi di stringhe di connessione con più nodi separati da virgola e per la creazione di connessioni di compensazione
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // read_only() incapsula l'interfaccia Executor; in caso di interruzione del trasporto, esegue il failover e il retry in modo sicuro
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // Le query di scrittura non vengono rieseguite silenziosamente dopo un'interruzione
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## Progettazione per l'ottimizzazione delle prestazioni

- Fusione in microbatch full-duplex della `Pipeline` condivisa [conn](https://github.com/anydb-run/api/tree/main/conn) (`auto_pipeline` è abilitata di default; può essere regolata o disabilitata tramite `auto_pipeline` e `auto_pipeline_limit`): le richieste concorrenti sulla stessa connessione vengono aggregate in microbatch di scrittura e inviate, mentre le risposte vengono riposizionate in ordine sequenziale nelle coroutine di lettura Leader-Follower.
- Annullamento out-of-band delle query e osservabilità: `Client` registra `BackendKeyData` durante la fase di handshake; è possibile inviare un `CancelRequest` tramite `cancel_query()` per interrompere le query lente sul server. Si supporta l'annullamento temporizzato tramite `cancel_on_timeout` e la registrazione dei tempi di esecuzione SQL tramite il hook `on_query`.
- Importazione ed esportazione in streaming con `COPY`: tramite un canale esclusivo, si supportano la scrittura batch con `copy_in` e l'output per-frame tramite callback con `copy_out`, in combinazione con il pool di connessioni a capacità limitata `Pool` per isolare le transazioni concorrenti.
- `@lru.Lru` Cache di istruzioni precompilate, decodifica delle colonne di risultato binario e deduplicazione single-flight: i handle precompilati per SQL con la stessa struttura vengono memorizzati in cache suddivisi per OID dei parametri; al primo inserimento in cache, `result_formats` viene precacolata in base a `@pg_proto.supports_binary_result`; in caso di hit della cache durante l'esecuzione, per le colonne con capacità di decodifica binaria nativa viene richiesto il formato binario, mentre per i `type_map` personalizzati o le colonne data/ora si mantiene il formato testo; durante un avvio a freddo concorrente della stessa SQL, le richieste di precompilazione vengono unificate tramite `@rt.Waiter`; al momento dell'evizione dalla cache, i messaggi `Close(S)` vengono aggregati in un unico round-trip per la nuova istruzione
- Protezione dello stato della transazione: impedisce l'invio di `BEGIN`, `COMMIT` e `ROLLBACK` non avvolti in `with_tx`; in caso di eccezione all'interno di `with_tx` o di cancellazione esterna tramite `@rt.race`, invia un `ROLLBACK` nella sezione non cancellabile

## Descrizione dell'interfaccia

### Configurazione e client standalone

- `Config::from_url(url)`: parsing delle stringhe di connessione `postgres://` / `postgresql://`, con supporto per `sslmode` (`prefer` / `allow` imposta `tls_optional`; se il server rifiuta TLS, ripiega su connessione non cifrata; `require` / `verify-*` richiedono TLS), `sslrootcert`, `sslnegotiation=direct`, `application_name`, `connect_timeout` e `auto_pipeline`; `Config` supporta inoltre `cancel_on_timeout`, `on_query`, `query_timeout_ms`, `stmt_cache_capacity` e `dialer`
- `Client`: `connect(conf)`, `connect_with(tr, conf)`, `with_client(conf, f)`, `query`, `query_one`, `query_scalar`, `exec`, `simple_query`, `with_tx`, `ping()`, `copy_in`, `copy_out`, `backend_key`, `cancel_query`, `auto_pipeline_enabled`, `flush_count`, `is_idle()`, `is_closed()`, `in_transaction()`, `transaction_status()`, `server_parameter(name)`, `next_notification()`, `try_next_notification()`, `take_notices()`, `set_type_decoder`, `close()`, `close_graceful()`
- `Notification`: struttura per notifiche asincrone, contenente `pid`, `channel`, `payload`
- `Pool` / `PoolConfig` / `with_pool(conf, f)`: pool di connessioni asincrone a limite dimensionale basato su semaforo, che supporta `with_conn`, `with_tx`, `idle_count()`, `total_count()`, `is_closed()`, `close()` e implementa `Executor`
- `Executor`, `Tx`, `QueryResult`, `Row`: chi implementa `Executor` deve fornire solo `query` e `simple_query`; `query_one` ed `exec` offrono un'implementazione predefinita basata su `query`

### Client peer ad alta disponibilità e tipi di errore

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`: riutilizza il modello di configurazione a singolo nodo tramite `node : Config` e, combinandolo con l'insieme dei nodi peer e con i parametri di backoff e hedging, viene schedulato da [peer](https://github.com/anydb-run/api/tree/main/peer)
- `PeerClient`: `connect(conf)`, `with_peer(conf, f)`, `read_only()`, `exec`, `query`, `query_one`, `query_scalar`, `simple_query`, `with_tx`, `ping()`, `active_peer()`, `is_closed()`, `reconnect()`, `close()`
- `ReadOnly`: implementa `Executor` per il routing in sola lettura e fornisce `query_scalar`, così che la logica del repository possa passare a un nodo replica peer o alla stessa istanza primaria
- `PgError`: `Transport(String)`, `Protocol(String)`, `Auth(String)`, `Server(@pg_proto.ServerError)`, `Decode(String)`, `Timeout`, `Closed`; fornisce i metodi `is_transport()` e `message()`

Per la codifica e la decodifica del protocollo sottostante, vedi [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto).

## Test con container locale

La directory contiene un ambiente di test PostgreSQL SCRAM-SHA-256 a due nodi, vedi [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml). Impostando `ANYDB_LIVE_DOCKER=1` ed eseguendo `moon test --target native pg` è possibile eseguire test di integrazione end-to-end su database reali.
