# conn

Submeta konekta motoro komuna al PostgreSQL kaj Valkey, provizanta duflankan mikroagregan Leader-Follower-pipon, ŝlosil-bazitan unuflankan konekto-kurtenan buferaron kaj limigitan semaforan konektpuŝon.

Kunigas duflankan socket-legadon kaj -skribadon, asinkronan skribagregadon, `@rt.pause()`-bazan amasan skribon, Leader-Follower-respondan malkodadon kaj distribuadon, samtempan nuligon kaj preterpasadon, kaj ekskluzivan transakcian pordon en unu pakaĵo, tiel ke supraj protokolklientoj povu koncentriĝi pri kadroanalizo kaj semantika tavolo. La submeta glitanta fluiga lega bufero `ReadBuf` troviĝas en [buf](https://github.com/anydb-run/api/tree/main/buf).

## Ekzemplo de uzado

Enkonduku en `moon.pkg`:

```moonbit
import {
  "anydb/api/conn",
}
```

Konstruu ĝeneralan duflankan pipojn surbaze de transporta tavolo kaj protokola kodiga-adaptaĵo, kaj reuzu konektojn laŭ nodo-adreso en la konektpuŝo:

```moonbit
// Adaptu la protokolojn de petaj kaj respondaj kadrofluoj per Codec
let pipe = @conn.Pipeline(
  transport,
  codec,
  closed_error=() => ClosedErr,
  map_net_error=err => TransportErr(err.message()),
)

// Plenumu duflanke samtempe; interne aŭtomate mikroagregu skribojn de najbaraj petoj
let reply = pipe.execute(wire_bytes, req)

// Kuretu konektojn laŭ adreso; la unua samtempa konekto estas aŭtomate unuflanke agregita
let pool = @conn.Pool(
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  closed_error=() => ClosedErr,
)
let client = pool.acquire("127.0.0.1:6379", () => connect_node())
```

## Dezajno kaj rendimento

- Mikroagrega skribagregado: sub la skriba reciproke ekskluda pordo, atendantaj kadroj estas unue kuretitaj, kaj `@rt.pause()` estas uzata por cedi la nunan mikrotaskan programan fragmenton. La mesaĝoj submetitaj de samtempaj koroj en la sama rondo estas kunmetitaj en unu skribon; la supro estas limigita de `WRITE_COALESCE_LIMIT`, reduktante sistemojnvoĉojn kaj interagojn kun la randa funkciigilo.
- Leader-Follower-lega kunfluo: en la sama momento nur unu gvida koro legas la transportan fluon, sinsekve liverante datumojn al la peto ĉe la vicoavaro aŭ preterpasante nuligitajn petojn. Antaŭ ol finiĝi aŭ eliri, ĝi vekiĝigas la sekvan atendanton, evitante konkuradon inter legantoj kaj misalĝustigon de la pipo.
- Transakcia ekskluziva pordo: `with_exclusive` blokas postajn ordinarajn samtempajn petojn ĝis la transakcio aŭ amasa operacio finiĝas, malhelpante aliajn korojn miksi siajn skribojn en la transakcian fluon.

## Interfaca priskribo

### Protokola adaptaĵo kaj duflanka pipo

- `Codec[Req, Resp]` kaj `StepResult[Resp]`: per `feed`, `step` kaj `on_fatal` ili malkuplas fragmentitan binaran enigan fluon de la determino pri petofino; `StepResult` enhavas `NeedMore`, `Done(Resp)` kaj `Failed(Error)`.
- `Pipeline(transport, codec, closed_error~, map_net_error~, coalesce_limit?)`: kreas duflankan konektan pipojn.
- `execute(wire, req, timeout_ms?, bypass_tx_gate?)` / `execute_with(encode_into, req, timeout_ms?, bypass_tx_gate?, on_flushed?)`: submetas bajtan tranĉaĵon aŭ rekte skribas en la komunan `@buf.ByteBuf` kaj atendas respondon.
- `with_exclusive(f)` / `pump_once()` / `wait_tx_idle(timeout_ms?)`: ekskluziva transakcia pordo, unuetaĝa pumpado de puŝaj kadroj kaj atendado ĝis la skriba vico estos libera.
- `auto_pipeline_enabled()` / `flush_count()` / `inflight_length()` / `is_idle()` / `is_closed()` / `fail_all(err)` / `transport()`: kontrolas la staton de la pipo kaj trankviligas erarojn.

### Konektpuŝo kaj erarklasifiko

- `Pool(is_closed~, close_conn~, closed_error~)`: konektpuŝo kun ŝlosil-bazita unuflanka reuzado, provizanta `acquire(key, open)`, `get_if_live(key)`, `invalidate(key)`, `close_all()`, `is_closed()` kaj `length()`.
- `BoundedPool(max_size?, acquire_timeout_ms?, open~, is_healthy~, close_conn~, closed_error~, timeout_error?)`: limigita prunt-restituiga konektpuŝo bazita sur semaforo, subtenanta sankontrolon post redono kaj `with_conn(f)`, `idle_count()`, `total_count()`, `is_closed()` kaj `close()`.
- `classify_error(err)` kaj `ErrKind` (`Closed`, `Timeout`, `Transport(String)`, `Other`): klasifikas submetajn erarojn en unuigitajn erarklasojn.

La fontkodo kaj testoj troviĝas en [conn](https://github.com/anydb-run/api/tree/main/conn).
