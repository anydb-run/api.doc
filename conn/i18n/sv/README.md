# conn

En underliggande anslutningsmotor som delas mellan PostgreSQL och Valkey. Erboder en full-duplex-mikropipeline med Leader-Follower-sammanslagning, en anslutningscachelagring med singel-fly-uppkoppling per nyckel samt en anslutningspool med begränsade semaforer.

Full-duplex-socketläsning och -skrivning, asynkron skrivningssammanslagning, batchvis flush med `@rt.pause()`, Leader-Follower-avkodning och -distribution, avbrytning av samtidiga operationer samt exklusiv transaktionsstyrning samlas i samma paket, så att protokollklienter på högre nivå kan fokusera på ramanalys och semantik. Den underliggande glidande strömbufferten för läsning, `ReadBuf`, finns i [buf](https://github.com/anydb-run/api/tree/main/buf).

## Användningsexempel

Importera i `moon.pkg`:

```moonbit
import {
  "anydb/api/conn",
}
```

Bygg en generell full-duplex-pipeline baserad på transportlagret och protokollkodningsadaptern, och återanvänd anslutningar i poolen per nodadress:

```moonbit
// Anpassa protokoll för strömmar av begäran- och svarsramar med Codec
let pipe = @conn.Pipeline(
  transport,
  codec,
  closed_error=() => ClosedErr,
  map_net_error=err => TransportErr(err.message()),
)

// Full-duplex samtidig exekvering; interna mikropaket slås automatiskt samman vid skrivning av intilliggande begäran
let reply = pipe.execute(wire_bytes, req)

// Cachelagra anslutningar per adress; samtidiga första anslutningar slås automatiskt samman med singel-fly-uppkoppling
let pool = @conn.Pool(
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  closed_error=() => ClosedErr,
)
let client = pool.acquire("127.0.0.1:6379", () => connect_node())
```

## Design och prestanda

- Mikropaketssammanslagning vid skrivning: Inom en exklusiv skrivsektion buffras först ramar som ska skickas, och `@rt.pause()` frigör den aktuella mikrouppgiftens schemaläggningsperiod. Meddelanden från samtidiga korutiner i samma omgång slås samman till en enda skrivoperation. Övre gränsen styrs av `WRITE_COALESCE_LIMIT`, vilket minskar antalet systemanrop och interaktioner med edge-runtime
- Leader-Follower-läskonvergens: Vid varje given tidpunkt läser endast en ledande korutin transportströmmen. Den levererar data i turordning till begäran i köns början eller hoppar över redan avbrutna begäran, och väcker nästa väntande korutin innan den slutförs eller avslutas, för att förhindra konkurrens mellan läsare och felpositionering i pipelinen
- Exklusiv transaktionsstyrning: `with_exclusive` blockerar efterföljande vanliga samtidiga begäran tills transaktionen eller batchoperationen har konvergerat, för att förhindra att andra korutiners skrivningar blandas in i transaktionsströmmen

## Gränssnittsbeskrivning

### Protokolladapter och full-duplex-pipeline

- `Codec[Req, Resp]` och `StepResult[Resp]`: Kopplar bort delad binär indata från bedömningen av när en begäran är slutförd via `feed`, `step` och `on_fatal`; `StepResult` innehåller `NeedMore`, `Done(Resp)`, `Failed(Error)`
- `Pipeline(transport, codec, closed_error~, map_net_error~, coalesce_limit?)`: Skapar en full-duplex anslutningspipeline
- `execute(wire, req, timeout_ms?, bypass_tx_gate?)` / `execute_with(encode_into, req, timeout_ms?, bypass_tx_gate?, on_flushed?)`: Skickar in en byte-slice eller skriver direkt i en delad `@buf.ByteBuf` och väntar på svar
- `with_exclusive(f)` / `pump_once()` / `wait_tx_idle(timeout_ms?)`: Exklusiv transaktionsstyrning, ett stegs hämtning och pushning av ramar samt väntan tills skrivkön är ledig
- `auto_pipeline_enabled()` / `flush_count()` / `inflight_length()` / `is_idle()` / `is_closed()` / `fail_all(err)` / `transport()`: Förfrågningar om pipelinestatus samt felhantering och konvergens

### Anslutningspool och felklassificering

- `Pool(is_closed~, close_conn~, closed_error~)`: En anslutningspool med singel-fly-uppkoppling per nyckel. Erboder `acquire(key, open)`, `get_if_live(key)`, `invalidate(key)`, `close_all()`, `is_closed()`, `length()`
- `BoundedPool(max_size?, acquire_timeout_ms?, open~, is_healthy~, close_conn~, closed_error~, timeout_error?)`: En anslutningspool med begränsad kapacitet baserad på semaforer. Stöder hälsokontroller vid återlämning samt `with_conn(f)`, `idle_count()`, `total_count()`, `is_closed()`, `close()`
- `classify_error(err)` och `ErrKind` (`Closed`, `Timeout`, `Transport(String)`, `Other`): Klassificerar underliggande fel i enhetliga felkategorier

Källkod och tester finns i [conn](https://github.com/anydb-run/api/tree/main/conn).
