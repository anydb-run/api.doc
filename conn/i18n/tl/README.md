# conn

Isang underlying connection engine na ibinabahagi sa pagitan ng PostgreSQL at Valkey, na nagbibigay ng full-duplex micro-batch coalescing na Leader-Follower pipeline, key-based single-flight connection caching pool, at bounded semaphore connection pool.

Pinagsasama-sama sa iisang package ang full-duplex socket read/write, asynchronous write coalescing, `@rt.pause()` batch flush, Leader-Follower response decoding at distribution, concurrent cancellation at skipping, at exclusive transaction gating, upang ang mga client sa upper-layer protocol ay makapag-focus sa frame parsing at semantic layer. Ang underlying sliding-stream read buffer na `ReadBuf` ay matatagpuan sa [buf](https://github.com/anydb-run/api/tree/main/buf).

## Halimbawa ng paggamit

I-import sa `moon.pkg`:

```moonbit
import {
  "anydb/api/conn",
}
```

Bumuo ng pangkalahatang full-duplex pipeline batay sa transport layer at protocol codec adapter, at muling gamitin ang mga koneksyon ayon sa node address sa loob ng connection pool:

```moonbit
// I-adapt ang request at response frame stream protocol gamit ang Codec
let pipe = @conn.Pipeline(
  transport,
  codec,
  closed_error=() => ClosedErr,
  map_net_error=err => TransportErr(err.message()),
)

// Full-duplex na concurrent execution; awtomatikong pinagsasama ng internal micro-batch ang magkakatabing request sa pagsulat
let reply = pipe.execute(wire_bytes, req)

// I-cache ang mga koneksyon ayon sa address; awtomatikong pinagsasama ang unang concurrent connection gamit ang single-flight
let pool = @conn.Pool(
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  closed_error=() => ClosedErr,
)
let client = pool.acquire("127.0.0.1:6379", () => connect_node())
```

## Disenyo at performance

- Micro-batch write coalescing: sa ilalim ng write mutex, i-cache muna ang mga frame na ihahatid at gamitin ang `@rt.pause()` para isuko ang kasalukuyang micro-task scheduling slice; pagsamahin ang mga mensaheng isinumite ng mga concurrent coroutine sa parehong round sa iisang pagsulat. Ang limitasyon nito ay kontrolado ng `WRITE_COALESCE_LIMIT`, na nagbabawas sa mga system call at round-trip interaction sa edge runtime.
- Leader-Follower read convergence: sa bawat sandali, isang lider na coroutine lamang ang magbabasa ng transport stream, sunud-sunod na maghahatid nito sa request sa unahan ng pila o lalaktawan ang mga kinansela nang request, at gigisingin ang susunod na naghihintay bago makumpleto o umalis, upang maiwasan ang reader contention at pagkakamali sa posisyon ng pipeline.
- Transaction exclusive gating: haharangan ng `with_exclusive` ang mga sumunod na ordinaryong concurrent request hanggang sa mag-converge ang transaction o batch operation, upang maiwasan ang paghahalo ng pagsulat mula sa ibang coroutine sa transaction stream.

## Mga paliwanag sa interface

### Protocol adapter at full-duplex pipeline

- `Codec[Req, Resp]` at `StepResult[Resp]`: pinaghihiwalay ang chunked binary input mula sa pagtukoy ng pagkumpleto ng request sa pamamagitan ng `feed`, `step`, at `on_fatal`; ang `StepResult` ay naglalaman ng `NeedMore`, `Done(Resp)`, at `Failed(Error)`.
- `Pipeline(transport, codec, closed_error~, map_net_error~, coalesce_limit?)`: lumilikha ng full-duplex connection pipeline.
- `execute(wire, req, timeout_ms?, bypass_tx_gate?)` / `execute_with(encode_into, req, timeout_ms?, bypass_tx_gate?, on_flushed?)`: nagsusumite ng byte slice o direktang nagsusulat sa shared `@buf.ByteBuf` at naghihintay ng tugon.
- `with_exclusive(f)` / `pump_once()` / `wait_tx_idle(timeout_ms?)`: exclusive transaction gating, one-step pumping at pag-push ng mga frame, at paghihintay na maging idle ang write queue.
- `auto_pipeline_enabled()` / `flush_count()` / `inflight_length()` / `is_idle()` / `is_closed()` / `fail_all(err)` / `transport()`: mga pagsusuri sa estado ng pipeline at pag-converge sa pagkabigo.

### Connection pool at pag-uuri ng error

- `Pool(is_closed~, close_conn~, closed_error~)`: isang connection pool na gumagamit ng key-based single-flight reuse, na nagbibigay ng `acquire(key, open)`, `get_if_live(key)`, `invalidate(key)`, `close_all()`, `is_closed()`, at `length()`.
- `BoundedPool(max_size?, acquire_timeout_ms?, open~, is_healthy~, close_conn~, closed_error~, timeout_error?)`: isang bounded connection pool na batay sa semaphore para sa paghiram at pagsasauli, na sumusuporta sa health check sa pagsasauli at sa `with_conn(f)`, `idle_count()`, `total_count()`, `is_closed()`, at `close()`.
- `classify_error(err)` at `ErrKind` (`Closed`, `Timeout`, `Transport(String)`, `Other`): inuuri ang mga underlying error sa mga pinag-isang kategorya ng error.

Ang source code at mga test ay makikita sa [conn](https://github.com/anydb-run/api/tree/main/conn).
