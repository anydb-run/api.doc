# conn

Ein underliggjande tilkoplingsmotor som delast mellom PostgreSQL og Valkey, med full-dupleks mikrobatch- og samanføyingsrøyr med Leader-Follower, nøkkelbasert single-flight-tilkoplingscache og ein avgrensa tilkoplingspool basert på semaforar.

Lesing og skriving av full-dupleks sokkatar, asynkron samanføying av skriv, batchvis tømming med `@rt.pause()`, dekoding og distribusjon av Leader-Follower-responsar, hopp over kansellerte samstundes oppgåver og eksklusiv transaksjonsport er samla i same pakke, slik at protokollklientar på høgare nivå kan konsentrere seg om rammeparsing og semantisk nivå. Den underliggjande glidande straumlesebufferten `ReadBuf` finst i [buf](https://github.com/anydb-run/api/tree/main/buf).

## Bruksempel

Importer i `moon.pkg`:

```moonbit
import {
  "anydb/api/conn",
}
```

Bygg ein generell full-dupleksrøyr basert på transportlaget og protokoll-avkoding-/kodingsadapterar, og gjenbruk tilkoplingar i tilkoplingspoolen etter nodeadresse:

```moonbit
// Tilpass straumprotokollar for førespurnads- og responsrammar med Codec
let pipe = @conn.Pipeline(
  transport,
  codec,
  closed_error=() => ClosedErr,
  map_net_error=err => TransportErr(err.message()),
)

// Full-dupleks samstundes køyring; innsidan samanføyar automatisk tilstøytande førespurnadsskriv i mikrobatchar
let reply = pipe.execute(wire_bytes, req)

// Cache-tilkoplingar etter adresse; den første samstundes tilkoplinga utfører automatisk single-flight-samanføying
let pool = @conn.Pool(
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  closed_error=() => ClosedErr,
)
let client = pool.acquire("127.0.0.1:6379", () => connect_node())
```

## Design og yting

- Mikrobatch-samanføying av skriv: Når ein går inn i den gjensidige utelukkingsporten for skriv, blir uteståande rammar først lagde i cache, og `@rt.pause()` frigjev den noverande mikrooppgåveplanleggingstidsbiten. Meldingar som samstundes korutinar i same runde leverer, blir slått saman til eitt enkelt skriv. Øvre grense er regulert av `WRITE_COALESCE_LIMIT`, noko som reduserer systemkall og rundreiser i samspel med køyretida ved kantane.
- Leader-Follower-lesing med konvergens: I same periode les berre éi leiar-korutin transportstraumen. Ho leverer dataa rekkjefølgjevis til førespurnaden øvst i køen eller hoppar over førespurnader som allereie er kansellerte. Før ho er ferdig eller avsluttar, vekkjar ho neste ventande korutin, slik at ein unngår konkurranse mellom lesarar og feiljustering av røyret.
- Eksklusiv transaksjonsport: `with_exclusive` blokkerer etterfølgjande vanlege samstundes førespurnader inntil transaksjonen eller batchoperasjonen er konvergent, og hindrar at skriv frå andre korutinar blandast inn i transaksjonsstraumen.

## Grensesnittskjering

### Protokolladapterar og full-dupleksrøyr

- `Codec[Req, Resp]` og `StepResult[Resp]`: Koplar frå kvarandre delvis binær inndata og avgjerdinga om at ei førespurnad er fullført, gjennom `feed`, `step` og `on_fatal`. `StepResult` omfattar `NeedMore`, `Done(Resp)` og `Failed(Error)`.
- `Pipeline(transport, codec, closed_error~, map_net_error~, coalesce_limit?)`: Opprettar ein full-dupleks tilkoplingsrøyr.
- `execute(wire, req, timeout_ms?, bypass_tx_gate?)` / `execute_with(encode_into, req, timeout_ms?, bypass_tx_gate?, on_flushed?)`: Leverer byte-snitt eller skriv direkte i den delte `@buf.ByteBuf` og ventar på respons.
- `with_exclusive(f)` / `pump_once()` / `wait_tx_idle(timeout_ms?)`: Eksklusiv transaksjonsport, eitt steg med henting og sending av rammar, og venting på at skrivekøen blir ledig.
- `auto_pipeline_enabled()` / `flush_count()` / `inflight_length()` / `is_idle()` / `is_closed()` / `fail_all(err)` / `transport()`: Tilstandsspørring for røyret og feilkonvergens.

### Tilkoplingspoolar og feilklassifisering

- `Pool(is_closed~, close_conn~, closed_error~)`: Ein tilkoplingspool med nøkkelbasert single-flight og gjenbruk, som tilbyr `acquire(key, open)`, `get_if_live(key)`, `invalidate(key)`, `close_all()`, `is_closed()` og `length()`.
- `BoundedPool(max_size?, acquire_timeout_ms?, open~, is_healthy~, close_conn~, closed_error~, timeout_error?)`: Ein avgrensa tilkoplingspool basert på semaforar med låne- og tilbakeleveringsmekanismar, med støtte for helsekontroll ved tilbakelevering samt `with_conn(f)`, `idle_count()`, `total_count()`, `is_closed()` og `close()`.
- `classify_error(err)` og `ErrKind` (`Closed`, `Timeout`, `Transport(String)`, `Other`): Klassifiserer underliggjande feil som ein samla feilkategori.

Kjeldekode og testar finst i [conn](https://github.com/anydb-run/api/tree/main/conn).
