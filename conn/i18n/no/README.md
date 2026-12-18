# conn

En felles underliggende tilkoblingsmotor for PostgreSQL og Valkey som tilbyr full-dupleks mikrobatch-sammenslåingsbaserte Leader-Follower-rørledninger, en nøkkelbasert single-flight-tilkoblingscache samt en semaforbasert begrenset tilkoblingspool.

Full-dupleks sokkellæsing og -skriving, asynkron skrive-sammenslåing, batchvis tømming med `@rt.pause()`, dekoding og distribusjon av Leader-Follower-respons, hopp over avbrutte samtidige forespørsler samt eksklusiv transaksjonskontroll er samlet i én pakke, slik at protokollklientene på høyere nivå kan fokusere på rammeanalyse og semantisk lag. Den underliggende glidende strømbuffer for lesing, `ReadBuf`, ligger i [buf](https://github.com/anydb-run/api/tree/main/buf).

## Brukseksempel

Importer i `moon.pkg`:

```moonbit
import {
  "anydb/api/conn",
}
```

Bygg en generell full-dupleks rørledning basert på transportlag og protokollkodningsadaptere, og gjenbruk tilkoblinger i tilkoblingspoolen etter nodeadresse:

```moonbit
// Tilpasser forespørsel- og responsrammestrømmer via Codec
let pipe = @conn.Pipeline(
  transport,
  codec,
  closed_error=() => ClosedErr,
  map_net_error=err => TransportErr(err.message()),
)

// Full-dupleks samtidig kjøring; mikrobatch-sammenslåing av tilstøtende skriftforespørsler skjer automatisk internt
let reply = pipe.execute(wire_bytes, req)

// Hurtigbufferer tilkoblinger etter adresse; første samtidige tilkobling slås automatisk sammen via single-flight
let pool = @conn.Pool(
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  closed_error=() => ClosedErr,
)
let client = pool.acquire("127.0.0.1:6379", () => connect_node())
```

## Design og ytelse

- Mikrobatch-skrivesammenslåing: Innenfor den eksklusive skrivelåsen bufferes først de ventende rammene, og `@rt.pause()` frigir den aktuelle mikrooppgavens planleggingsperiode. Meldinger fra samtidige korutiner i samme runde slås sammen til én enkelt skriv. Øvre grense gis av `WRITE_COALESCE_LIMIT`, noe som reduserer antall systemkall og rundreiser i randtidsmiljøet.
- Leader-Follower-lesekonvergens: På ethvert tidspunkt leser bare én ledende korutin transportstrømmen. Data leveres sekvensielt til forespørselen øverst i køen eller hoppes over for avbrutte forespørsler. Neste venter vekkes før fullføring eller avslutting, noe som unngår konkurranse mellom lesere og feiljustering av rørledningen.
- Eksklusiv transaksjonskontroll: `with_exclusive` blokkerer etterfølgende vanlige samtidige forespørsler inntil transaksjonen eller batchoperasjonen er fullført, slik at skrivinger fra andre korutiner ikke blander seg inn i transaksjonsstrømmen.

## Grensesnittsdokumentasjon

### Protokolladaptere og full-dupleks rørledninger

- `Codec[Req, Resp]` og `StepResult[Resp]`: Knytter delvis binær inndata og avgjørelser om fullførte forespørsler fra hverandre gjennom `feed`, `step` og `on_fatal`. `StepResult` inneholder `NeedMore`, `Done(Resp)` og `Failed(Error)`.
- `Pipeline(transport, codec, closed_error~, map_net_error~, coalesce_limit?)`: Oppretter en full-dupleks tilkoblingsrørledning.
- `execute(wire, req, timeout_ms?, bypass_tx_gate?)` / `execute_with(encode_into, req, timeout_ms?, bypass_tx_gate?, on_flushed?)`: Sender inn en byteseksjon eller skriver direkte til en delt `@buf.ByteBuf` og venter på respons.
- `with_exclusive(f)` / `pump_once()` / `wait_tx_idle(timeout_ms?)`: Eksklusiv transaksjonskontroll, engangsinnhenting og -sending av rammer samt venting på at skrivekøen blir ledig.
- `auto_pipeline_enabled()` / `flush_count()` / `inflight_length()` / `is_idle()` / `is_closed()` / `fail_all(err)` / `transport()`: Forespørsler om rørledningens tilstand og feilkonvergens.

### Tilkoblingspooler og feilklassifisering

- `Pool(is_closed~, close_conn~, closed_error~)`: En tilkoblingspool med nøkkelbasert single-flight-gjenbruk. Tilbyr `acquire(key, open)`, `get_if_live(key)`, `invalidate(key)`, `close_all()`, `is_closed()` og `length()`.
- `BoundedPool(max_size?, acquire_timeout_ms?, open~, is_healthy~, close_conn~, closed_error~, timeout_error?)`: En semaforbasert, begrenset utlåns- og tilbakeleveringspool for tilkoblinger. Støtter helsekontroll ved tilbakelevering samt `with_conn(f)`, `idle_count()`, `total_count()`, `is_closed()` og `close()`
- `classify_error(err)` og `ErrKind` (`Closed`, `Timeout`, `Transport(String)`, `Other`): Klassifiserer feil fra lavere nivåer til en enhetlig feilkategori

Kildekode og tester finnes i [conn](https://github.com/anydb-run/api/tree/main/conn).
