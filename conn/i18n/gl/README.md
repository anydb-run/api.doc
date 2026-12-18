# conn

Motor de conexión subxacente compartido entre PostgreSQL e Valkey, que ofrece un cano Leader-Follower dúplex con combinación de microlotes, un conxunto de caché para conexións independentes por clave e un conxunto de conexións limitado mediante semáforos.

Concentra nun único paquete a lectura e escritura dúplex de sockets, a combinación asíncrona de escrituras, a descarga por lotes mediante `@rt.pause()`, a descodificación e distribución de respostas Leader-Follower, o salto de solicitudes concurrentes canceladas e o control exclusivo de transaccións, de modo que o cliente do protocolo de nivel superior se centre na análise de fotogramas e na capa semántica. O búfer de lectura por fluxo deslizante de baixo nivel `ReadBuf` atópase en [buf](https://github.com/anydb-run/api/tree/main/buf).

## Exemplo de uso

Importar en `moon.pkg`:

```moonbit
import {
  "anydb/api/conn",
}
```

Construír un cano dúplex xeral baseado na capa de transporte e no adaptador de codificación/decodificación de protocolos, e reutilizar conexións no conxunto de conexións segundo a dirección do nodo:

```moonbit
// Adaptar os fluxos de fotogramas de solicitudes e respostas mediante Codec
let pipe = @conn.Pipeline(
  transport,
  codec,
  closed_error=() => ClosedErr,
  map_net_error=err => TransportErr(err.message()),
)

// Execución concurrente dúplex; internamente combínanse automaticamente en microlotes as escrituras de solicitudes adxacentes
let reply = pipe.execute(wire_bytes, req)

// Almacenar en caché as conexións por dirección; a primeira conexión concurrente combínase automaticamente de forma independente
let pool = @conn.Pool(
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  closed_error=() => ClosedErr,
)
let client = pool.acquire("127.0.0.1:6379", () => connect_node())
```

## Deseño e rendemento

- Combinación de microlotes de escritura: baixo o control do mutex de escritura, almacénanse en caché os fotogramas pendentes e úsase `@rt.pause()` para ceder a fatia de axendamento da microtarefa actual; así, os paquetes enviados por corutinas concurrentes da mesma rolda únense nunha única escritura. O límite vén determinado por `WRITE_COALESCE_LIMIT`, o que reduce as chamadas ao sistema e as idas e voltas coa capa de execución en tempo real.
- Converxencia de lectura Leader-Follower: nun mesmo momento, só unha corutina líder le o fluxo de transporte e entrega os datos, por orde, á solicitude situada á cabeza da cola ou omite as solicitudes xa canceladas. Antes de completar a operación ou saír, esperta a seguinte corutina á espera, evitando así a contención entre lectores e o desfasamento do cano.
- Control exclusivo de transaccións: `with_exclusive` bloquea as solicitudes concurrentes ordinarias posteriores ata que a transacción ou a operación por lotes conclúa, impedindo que outras corutinas introduzan escrituras no fluxo da transacción.

## Descrición das interfaces

### Adaptadores de protocolo e canos dúplex

- `Codec[Req, Resp]` e `StepResult[Resp]`: desacoplan a entrada binaria fragmentada da determinación da finalización da solicitude mediante `feed`, `step` e `on_fatal`; `StepResult` inclúe `NeedMore`, `Done(Resp)` e `Failed(Error)`.
- `Pipeline(transport, codec, closed_error~, map_net_error~, coalesce_limit?)`: crea un cano de conexión dúplex.
- `execute(wire, req, timeout_ms?, bypass_tx_gate?)` / `execute_with(encode_into, req, timeout_ms?, bypass_tx_gate?, on_flushed?)`: envían un fragmento de bytes ou escriben directamente nun `@buf.ByteBuf` compartido e agardan a resposta.
- `with_exclusive(f)` / `pump_once()` / `wait_tx_idle(timeout_ms?)`: control exclusivo de transaccións, extracción e envío dun único paso de fotogramas e espera a que a cola de escritura quede baleira.
- `auto_pipeline_enabled()` / `flush_count()` / `inflight_length()` / `is_idle()` / `is_closed()` / `fail_all(err)` / `transport()`: consulta do estado do cano e recuperación ante fallos.

### Conxunto de conexións e clasificación de erros

- `Pool(is_closed~, close_conn~, closed_error~)`: conxunto de conexións que reutiliza conexións mediante combinación independente por clave; ofrece `acquire(key, open)`, `get_if_live(key)`, `invalidate(key)`, `close_all()`, `is_closed()` e `length()`.
- `BoundedPool(max_size?, acquire_timeout_ms?, open~, is_healthy~, close_conn~, closed_error~, timeout_error?)`: conxunto de conexións limitado baseado en semáforos, que permite devolver conexións tras comprobar a súa saúde e ofrece `with_conn(f)`, `idle_count()`, `total_count()`, `is_closed()` e `close()`.
- `classify_error(err)` e `ErrKind` (`Closed`, `Timeout`, `Transport(String)`, `Other`): clasifican os erros de baixo nivel en categorías de erro unificadas.

Código fonte e probas en [conn](https://github.com/anydb-run/api/tree/main/conn).
