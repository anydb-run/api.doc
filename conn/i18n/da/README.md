# conn

En underliggende forbindelsesmotor, som deles af PostgreSQL og Valkey, og som tilbyder fulddupleks Leader-Follower-pipelines med mikrobatch-sammenlægning, en nøglebaseret cachepulje med singleflight-forbindelsesoprettelse samt semaforbegrænsede forbindelsespuljer.

Samler fulddupleks-læsning og -skrivning af sockets, asynkron sammenlægning af skrivninger, batchvis flush med `@rt.pause()`, afkodning og fordeling af Leader-Follower-svar, overspringning af samtidigt annullerede anmodninger samt eksklusiv transaktionsspærring i én pakke, så protokolklienterne på de overliggende lag kan koncentrere sig om frame-fortolkning og semantiklaget. Den underliggende glidende streaming-læsebuffer `ReadBuf` findes i [buf](https://github.com/anydb-run/api/tree/main/buf).

## Brugseksempel

Importér i `moon.pkg`:

```moonbit
import {
  "anydb/api/conn",
}
```

Opbyg en generel fulddupleks-pipeline baseret på transportlaget og adaptere til protokolkodning og -afkodning, og genbrug forbindelser i forbindelsespuljen efter nodeadresse:

```moonbit
// Brug Codec til at tilpasse protokoller med framestrømme for anmodninger og svar
let pipe = @conn.Pipeline(
  transport,
  codec,
  closed_error=() => ClosedErr,
  map_net_error=err => TransportErr(err.message()),
)

// Fulddupleks, samtidig udførelse med intern automatisk mikrobatch-sammenlægning af skrivninger fra tilstødende anmodninger
let reply = pipe.execute(wire_bytes, req)

// Cache forbindelser efter adresse; samtidige første forbindelsesforsøg slås automatisk sammen via singleflight
let pool = @conn.Pool(
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  closed_error=() => ClosedErr,
)
let client = pool.acquire("127.0.0.1:6379", () => connect_node())
```

## Design og ydeevne

- Sammenlægning af mikrobatch-skrivninger: Bag skrivemutex-spærringen cachelagres først frames, der venter på afsendelse, og `@rt.pause()` frigiver den aktuelle mikroopgaves planlægningstidskvantum. Meddelelser, som samtidige coroutiner indsender i samme runde, samles til én skrivning. Loftet styres af `WRITE_COALESCE_LIMIT`, hvilket reducerer systemkald og rundtursinteraktioner med edge-runtimen
- Konvergens af Leader-Follower-læsning: Kun én leder-coroutine læser transportstrømmen ad gangen og leverer den efter tur til anmodningen forrest i køen eller springer annullerede anmodninger over. Før afslutning eller exit vækkes den næste ventende coroutine, så konkurrence mellem samtidige læsere og fejljustering i pipelinen undgås
- Eksklusiv transaktionsspærring: `with_exclusive` blokerer efterfølgende almindelige samtidige anmodninger, indtil transaktionen eller batchoperationen er afsluttet, så skrivninger fra andre coroutiner ikke blandes ind i transaktionsstrømmen

## Grænsefladebeskrivelse

### Protokoladaptere og fulddupleks-pipelines

- `Codec[Req, Resp]` og `StepResult[Resp]`: Afkobler binære input i bidder fra vurderingen af, om en anmodning er færdig, via `feed`, `step` og `on_fatal`; `StepResult` omfatter `NeedMore`, `Done(Resp)` og `Failed(Error)`
- `Pipeline(transport, codec, closed_error~, map_net_error~, coalesce_limit?)`: Opretter en fulddupleks-forbindelsespipeline
- `execute(wire, req, timeout_ms?, bypass_tx_gate?)` / `execute_with(encode_into, req, timeout_ms?, bypass_tx_gate?, on_flushed?)`: Indsender et byte-slice eller skriver direkte til en delt `@buf.ByteBuf` og venter på svar
- `with_exclusive(f)` / `pump_once()` / `wait_tx_idle(timeout_ms?)`: Eksklusiv transaktionsspærring, pumpning af push-frames i enkelte trin samt venten på, at skrivekøen bliver ledig
- `auto_pipeline_enabled()` / `flush_count()` / `inflight_length()` / `is_idle()` / `is_closed()` / `fail_all(err)` / `transport()`: Forespørgsler om pipelinestatus og samlet fejlhåndtering

### Forbindelsespuljer og fejlklassificering

- `Pool(is_closed~, close_conn~, closed_error~)`: En forbindelsespulje med nøglebaseret singleflight-genbrug, som tilbyder `acquire(key, open)`, `get_if_live(key)`, `invalidate(key)`, `close_all()`, `is_closed()` og `length()`
- `BoundedPool(max_size?, acquire_timeout_ms?, open~, is_healthy~, close_conn~, closed_error~, timeout_error?)`: En semaforbaseret, begrænset pulje til udlån og returnering af forbindelser, som understøtter sundhedstjek ved returnering samt `with_conn(f)`, `idle_count()`, `total_count()`, `is_closed()` og `close()`
- `classify_error(err)` og `ErrKind` (`Closed`, `Timeout`, `Transport(String)`, `Other`): Klassificerer underliggende fejl i ensartede fejlkategorier

Kildekode og tests findes i [conn](https://github.com/anydb-run/api/tree/main/conn).
