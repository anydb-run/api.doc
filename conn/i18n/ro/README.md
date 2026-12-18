# conn

Motorul de conectare subiacent, partajat între PostgreSQL și Valkey, care oferă pipeline-uri Leader-Follower full-duplex cu coalescență în micro-loturi, un pool de cache pentru stabilirea conexiunilor prin „single-flight" pe cheie și un pool de conexiuni cu semnale cu limită.

Centralizează în același pachet citirea și scrierea full-duplex pe socket, coalescența asincronă a scrierilor, golirea în loturi prin `@rt.pause()`, decodarea și distribuirea răspunsurilor Leader-Follower, omiterea la anulare concurentă și portiera exclusivă de tranzacție, astfel încât clienții de protocol de nivel superior să se concentreze pe analizarea cadrelor și pe stratul semantic. Bufferul subiacent de citire în flux glisant `ReadBuf` se află în [buf](https://github.com/anydb-run/api/tree/main/buf).

## Exemplu de utilizare

Se importă în `moon.pkg`:

```moonbit
import {
  "anydb/api/conn",
}
```

Construiește un pipeline full-duplex generic pe baza stratului de transport și a adaptatorilor de codificare/decodificare a protocolului, apoi reutilizează conexiunile din pool pe baza adresei nodului:

```moonbit
// Adaptează fluxul de cadre de cerere și răspuns prin Codec
let pipe = @conn.Pipeline(
  transport,
  codec,
  closed_error=() => ClosedErr,
  map_net_error=err => TransportErr(err.message()),
)

// Execuție concurentă full-duplex, coalescență automată internă în micro-loturi a scrierilor de cereri adiacente
let reply = pipe.execute(wire_bytes, req)

// Cache pe adresă pentru conexiuni; prima conexiune concurentă se îmbină automat prin single-flight
let pool = @conn.Pool(
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  closed_error=() => ClosedErr,
)
let client = pool.acquire("127.0.0.1:6379", () => connect_node())
```

## Design și performanță

- Coalescența scrierilor în micro-loturi: sub mutex-ul de scriere, cadrele în așteptare sunt mai întâi stocate în cache, iar `@rt.pause()` cedează bucla de planificare a micro-task-ului curent; mesajele trimise de corutinele concurente din aceeași rundă sunt îmbinate într-o singură scriere, cu limita impusă de `WRITE_COALESCE_LIMIT`, reducând apelurile de sistem și round-trip-urile cu runtime-ul la margine
- Convergența lecturii Leader-Follower: la un moment dat, o singură rutină condusă citește fluxul de transport, livrând în ordinea cozii cererii din frunte sau omițând cererile deja anulate; înainte de finalizare sau ieșire, trezește următorul așteptător, evitând concurența între cititori și deplasarea incorectă în pipeline
- Portiera exclusivă de tranzacție: `with_exclusive` blochează cererile concurente obișnuite ulterioare până la convergența tranzacției sau a operației în lot, prevenind intrarea scrierilor altor corutine în fluxul de tranzacție

## Descrierea interfețelor

### Adaptoare de protocol și pipeline-uri full-duplex

- `Codec[Req, Resp]` și `StepResult[Resp]`: decuplează intrarea binară fragmentată de determinarea finalizării cererii prin `feed`, `step` și `on_fatal`; `StepResult` conține `NeedMore`, `Done(Resp)`, `Failed(Error)`
- `Pipeline(transport, codec, closed_error~, map_net_error~, coalesce_limit?)`: creează un pipeline de conexiune full-duplex
- `execute(wire, req, timeout_ms?, bypass_tx_gate?)` / `execute_with(encode_into, req, timeout_ms?, bypass_tx_gate?, on_flushed?)`: trimite o secvență de octeți sau scrie direct în `@buf.ByteBuf` partajat și așteaptă răspunsul
- `with_exclusive(f)` / `pump_once()` / `wait_tx_idle(timeout_ms?)`: portiera exclusivă de tranzacție, extragerea pas cu pas a cadrelor de împingere și așteptarea eliberării cozii de scriere
- `auto_pipeline_enabled()` / `flush_count()` / `inflight_length()` / `is_idle()` / `is_closed()` / `fail_all(err)` / `transport()`: interogarea stării pipeline-ului și recuperarea în caz de eroare

### Pool de conexiuni și clasificarea erorilor

- `Pool(is_closed~, close_conn~, closed_error~)`: pool de conexiuni cu reutilizare single-flight pe cheie, oferind `acquire(key, open)`、`get_if_live(key)`、`invalidate(key)`、`close_all()`、`is_closed()`、`length()`
- `BoundedPool(max_size?, acquire_timeout_ms?, open~, is_healthy~, close_conn~, closed_error~, timeout_error?)`: pool de conexiuni delimitat, bazat pe semafor, cu verificare de sănătate la returnare, oferind `with_conn(f)`、`idle_count()`、`total_count()`、`is_closed()`、`close()`
- `classify_error(err)` și `ErrKind`（`Closed`、`Timeout`、`Transport(String)`、`Other`）: clasează erorile de nivel inferior în categorii unificate de erori

Sursa și testele se găsesc în [conn](https://github.com/anydb-run/api/tree/main/conn).
