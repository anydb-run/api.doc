# conn

Een onderliggende verbindingsengine, gedeeld door PostgreSQL en Valkey, die full-duplex micro-batch coalescing Leader-Follower-pipelines, een key-based single-flight verbindingscachepool en een connection pool met begrensde semaforen biedt.

Full-duplex socket-lezen en -schrijven, asynchrone schrijfsamenvoeging, batch-flushing via `@rt.pause()`, Leader-Follower-responsdecodering en -distributie, gelijktijdig annuleren en overslaan en exclusieve transactie-gating zijn gecentraliseerd in één pakket, zodat de bovenliggende protocolclient zich kan concentreren op frameparsering en de semantische laag. De onderliggende sliding-stream leesbuffer `ReadBuf` bevindt zich in [buf](https://github.com/anydb-run/api/tree/main/buf).

## Gebruiksvoorbeeld

Importeren in `moon.pkg`:

```moonbit
import {
  "anydb/api/conn",
}
```

Bouw een algemene full-duplex-pipeline op basis van de transportlaag en de protocol-encoder/decoder-adapter, en hergebruik verbindingen in de connection pool per node-adres:

```moonbit
// Pas het protocol voor request- en response-framestromen aan via Codec
let pipe = @conn.Pipeline(
  transport,
  codec,
  closed_error=() => ClosedErr,
  map_net_error=err => TransportErr(err.message()),
)

// Full-duplex gelijktijdige uitvoering; interne automatische micro-batch-samenvoeging van schrijfoperaties voor opeenvolgende requests
let reply = pipe.execute(wire_bytes, req)

// Verbindingen cachen per adres; gelijktijdige eerste connecties worden automatisch single-flight samengevoegd
let pool = @conn.Pool(
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  closed_error=() => ClosedErr,
)
let client = pool.acquire("127.0.0.1:6379", () => connect_node())
```

## Ontwerp en prestaties

- Micro-batch schrijfsamenvoeging: onder de schrijfmutex worden te verzenden frames eerst gecached en met `@rt.pause()` de huidige microtaak-planningslice vrijgegeven; berichten die in dezelfde ronde door gelijktijdige coroutines zijn ingediend, worden samengevoegd tot één enkele schrijfoperatie. De bovengrens wordt bepaald door `WRITE_COALESCE_LIMIT`, wat het aantal systeemoproepen en de interactierondes met de edge-runtime vermindert
- Leader-Follower leesconvergentie: op elk moment leest slechts één leidende coroutine de transportstroom; deze levert berichten achtereenvolgens aan de eerste request in de wachtrij of slaat reeds geannuleerde requests over. Voordat de coroutine is afgerond of is beëindigd, wordt de volgende wachter gewekt, zodat gelijktijdige lezerconcurrence en pipeline-schakeling worden voorkomen
- Exclusieve transactie-gating: `with_exclusive` blokkeert latere reguliere gelijktijdige requests totdat de transactie of batchoperatie is afgerond, zodat schrijfoperaties van andere coroutines niet in de transactiestroom kunnen worden verward

## Interfacebeschrijving

### Protocoladapter en full-duplex-pipeline

- `Codec[Req, Resp]` en `StepResult[Resp]`: met `feed`, `step` en `on_fatal` worden binaire invoer in blokken en de vaststelling van een voltooide request van elkaar losgekoppeld; `StepResult` bevat `NeedMore`, `Done(Resp)` en `Failed(Error)`
- `Pipeline(transport, codec, closed_error~, map_net_error~, coalesce_limit?)`: creëert een full-duplex verbindingspipeline
- `execute(wire, req, timeout_ms?, bypass_tx_gate?)` / `execute_with(encode_into, req, timeout_ms?, bypass_tx_gate?, on_flushed?)`: dient een byteslice in of schrijft rechtstreeks naar een gedeelde `@buf.ByteBuf` en wacht op de respons
- `with_exclusive(f)` / `pump_once()` / `wait_tx_idle(timeout_ms?)`: exclusieve transactie-gating, stapsgewijs pumpen en pushen van frames en wachten tot de schrijfwachtrij vrij is
- `auto_pipeline_enabled()` / `flush_count()` / `inflight_length()` / `is_idle()` / `is_closed()` / `fail_all(err)` / `transport()`: pipeline-statusopvragen en foutconvergentie

### Connection pool en foutclassificatie

- `Pool(is_closed~, close_conn~, closed_error~)`: een connection pool met key-based single-flight-hergebruik, met `acquire(key, open)`, `get_if_live(key)`, `invalidate(key)`, `close_all()`, `is_closed()` en `length()`
- `BoundedPool(max_size?, acquire_timeout_ms?, open~, is_healthy~, close_conn~, closed_error~, timeout_error?)`: een connection pool met begrensde semaforen voor lenen en teruggeven, met gezondheidscontroles bij teruggeven en `with_conn(f)`, `idle_count()`, `total_count()`, `is_closed()` en `close()`
- `classify_error(err)` en `ErrKind` (`Closed`, `Timeout`, `Transport(String)`, `Other`): classificeert onderliggende fouten in uniforme foutcategorieën

Zie voor de broncode en tests [conn](https://github.com/anydb-run/api/tree/main/conn).
