# conn

Motore di connessione sottostante condiviso tra PostgreSQL e Valkey, che offre una pipeline Leader-Follower full-duplex con micro-batching e fusione, un pool di cache per la prima connessione singola per chiave e un pool di connessioni con semaforo a limite.

Riunisce in un unico pacchetto la lettura/scrittura full-duplex su socket, la fusione asincrona delle scritture, il flush batch tramite `@rt.pause()`, la decodifica e distribuzione delle risposte Leader-Follower, l'interruzione concorrente con salto delle operazioni annullate e il controllo esclusivo delle transazioni, consentendo ai client del protocollo di livello superiore di concentrarsi sull'analisi dei frame e sul livello semantico. Il buffer di lettura a flusso scorrevole sottostante `ReadBuf` si trova in [buf](https://github.com/anydb-run/api/tree/main/buf).

## Esempio d'uso

Importare in `moon.pkg`:

```moonbit
import {
  "anydb/api/conn",
}
```

Costruire una pipeline full-duplex generica basata sull'adattatore del livello di trasporto e della codifica/decodifica del protocollo, e riutilizzare le connessioni nel pool in base all'indirizzo del nodo:

```moonbit
// Adattare i flussi di frame di richiesta e risposta tramite Codec
let pipe = @conn.Pipeline(
  transport,
  codec,
  closed_error=() => ClosedErr,
  map_net_error=err => TransportErr(err.message()),
)

// Esecuzione concorrente full-duplex; all'interno le scritture di richieste adiacenti vengono automaticamente micro-batchizzate e fuse
let reply = pipe.execute(wire_bytes, req)

// Cache delle connessioni per indirizzo; la prima connessione concorrente viene automaticamente fusa in un'unica operazione
let pool = @conn.Pool(
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  closed_error=() => ClosedErr,
)
let client = pool.acquire("127.0.0.1:6379", () => connect_node())
```

## Progettazione e prestazioni

- Fusione micro-batch delle scritture: all'interno del mutex di scrittura, i frame da inviare vengono prima messi in cache e, tramite `@rt.pause()`, si cede lo slice di scheduling della micro-task corrente; i messaggi inviati da coroutine concorrenti nello stesso ciclo vengono quindi uniti in una singola scrittura. Il limite è regolato da `WRITE_COALESCE_LIMIT`, riducendo le chiamate di sistema e gli scambi di andata e ritorno durante l'esecuzione ai margini.
- Convergenza della lettura Leader-Follower: in ogni momento, solo una coroutine leader legge il flusso di trasporto, inoltrando i dati in sequenza alla richiesta in testa alla coda o saltando quelle già annullate; prima di completare o uscire, risveglia la successiva in attesa, evitando contese tra lettori e disallineamenti della pipeline.
- Controllo esclusivo delle transazioni: `with_exclusive` blocca le successive richieste concorrenti ordinarie fino a quando la transazione o l'operazione batch non si sono concluse, impedendo che scritture di altre coroutine si mescolino al flusso transazionale.

## Descrizione delle interfacce

### Adattatore del protocollo e pipeline full-duplex

- `Codec[Req, Resp]` e `StepResult[Resp]`: tramite `feed`, `step` e `on_fatal`, disaccoppiano l'input binario suddiviso in blocchi dalla determinazione del completamento della richiesta; `StepResult` include `NeedMore`, `Done(Resp)`, `Failed(Error)`.
- `Pipeline(transport, codec, closed_error~, map_net_error~, coalesce_limit?)`: crea una pipeline di connessione full-duplex.
- `execute(wire, req, timeout_ms?, bypass_tx_gate?)` / `execute_with(encode_into, req, timeout_ms?, bypass_tx_gate?, on_flushed?)`: invia un slice di byte o scrive direttamente in un `@buf.ByteBuf` condiviso, attendendo la risposta.
- `with_exclusive(f)` / `pump_once()` / `wait_tx_idle(timeout_ms?)`: controllo esclusivo delle transazioni, pompaggio singolo dei frame in uscita e attesa che la coda di scrittura sia libera.
- `auto_pipeline_enabled()` / `flush_count()` / `inflight_length()` / `is_idle()` / `is_closed()` / `fail_all(err)` / `transport()`: interrogazione dello stato della pipeline e gestione dei guasti.

### Pool di connessioni e classificazione degli errori

- `Pool(is_closed~, close_conn~, closed_error~)`: pool di connessioni che riutilizza le connessioni tramite operazione singola per chiave; fornisce `acquire(key, open)`, `get_if_live(key)`, `invalidate(key)`, `close_all()`, `is_closed()`, `length()`.
- `BoundedPool(max_size?, acquire_timeout_ms?, open~, is_healthy~, close_conn~, closed_error~, timeout_error?)`: pool di connessioni a limite basato su semaforo, con restituzione e controllo di salute; supporta `with_conn(f)`, `idle_count()`, `total_count()`, `is_closed()`, `close()`.
- `classify_error(err)` e `ErrKind` (`Closed`, `Timeout`, `Transport(String)`, `Other`): classificano gli errori sottostanti in categorie unificate.

Il codice sorgente e i test sono disponibili in [conn](https://github.com/anydb-run/api/tree/main/conn).
