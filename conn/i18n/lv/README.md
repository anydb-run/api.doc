# conn

PostgreSQL un Valkey kopī izmantotais zemā līmeņa savienojumu dzinējs nodrošina pilndupleksu mikrogrupu apvienošanas Leader-Follower cauruļvadu, atslēgas principā darbināmu vienreizēju savienojumu izveides kešatmiņu un ierobežota semafora savienojumu pulku.

Vienā paketē apvienots pilnduplexa ligzdas lasīšanas un rakstīšanas, asinhronās rakstīšanas apvienošanas, `@rt.pause()` masveida datu nosūtīšanas, Leader-Follower atbilžu dekodēšanas un izplatīšanas, konkurento darbību atcelšanas un izlaišanas, kā arī ekskluzīvā darījumu vārta risinājums, lai augšlīmeņa protokola klienti varētu koncentrēties uz kadru analīzi un semantisko līmeni. Zemākā līmeņa slīdošā plūsmas lasīšanas buferis `ReadBuf` atrodas šeit: [buf](https://github.com/anydb-run/api/tree/main/buf).

## Lietošanas piemēri

Importējiet `moon.pkg`：

```moonbit
import {
  "anydb/api/conn",
}
```

Uz transporta slāņa un protokola kodēšanas/dekodēšanas adapteru pamata izveidot universālu pilnduplexa cauruli un savienojumu krātuvē atkārtoti izmantot savienojumus pēc mezgla adreses:

```moonbit
// Ar Codec palīdzību pielāgot pieprasījumu un atbilšu kadru plūsmas protokolu
let pipe = @conn.Pipeline(
  transport,
  codec,
  closed_error=() => ClosedErr,
  map_net_error=err => TransportErr(err.message()),
)

// Pilnduplexa konkurenta izpilde; iekšēji automātiski mikrogrupās apvieno blakus esošo pieprasījumu rakstīšanu
let reply = pipe.execute(wire_bytes, req)

// Saskaņā ar adresi kešatmiņā glabāt savienojumus; konkurenta pirmajā savienojumā automātiski apvienot vienreizējo izpildi
let pool = @conn.Pool(
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  closed_error=() => ClosedErr,
)
let client = pool.acquire("127.0.0.1:6379", () => connect_node())
```

## Arhitektūra un veiktspēja

- Mikrogrupveida rakstīšanas apvienošana: rakstīšanas savstarpējas izslēgšanas vārtā vispirms kešatmiņā saglabā nogaidāmos kadrus un ar `@rt.pause()` atbrīvo pašreizējo mikrouzdevumu plānošanas sprīdi, apvienojot tajā pašā ciklā konkurento koretīnu nosūtītās ziņas vienā rakstīšanas darbībā; maksimālo apjomu ierobežo `WRITE_COALESCE_LIMIT`, tādējādi samazinot sistēmas izsaukumu skaitu un mijiedarbības turp-atpakaļ robežas izpildlaikā
- Leader-Follower lasīšanas sinhronizācija: vienlaikus tikai viena vadītāja koretīna lasa transporta plūsmu, secīgi nodojot datus pieprasījumam rindas sākumā vai izlaižot jau atceltos pieprasījumus; pirms pabeigšanas vai iziešanas pamodina nākamo gaidītāju, novēršot lasītāju konkurences sacensību un caurules novirzīšanos
- Darījumu ekskluzivitātes vārta kontrole: `with_exclusive` bloķē turpmākos parastos konkurentos pieprasījumus, līdz darījums vai masveida operācija ir pabeigta, neļaujot citu koretīnu rakstītajiem datiem iejaucoties darījuma plūsmā

## Saskarnes apraksts

### Protokola adapteri un pilnduplexa caurule

- `Codec[Req, Resp]` un `StepResult[Resp]`: izmantojot `feed`, `step`, `on_fatal`, atsaista saikni starp sadalītu bināro ievadi un pieprasījuma pabeigšanas noteikšanu; `StepResult` ietver `NeedMore`, `Done(Resp)`, `Failed(Error)`
- `Pipeline(transport, codec, closed_error~, map_net_error~, coalesce_limit?)`: izveido pilnduplexa savienojuma cauruli
- `execute(wire, req, timeout_ms?, bypass_tx_gate?)` / `execute_with(encode_into, req, timeout_ms?, bypass_tx_gate?, on_flushed?)`: nosūta baitu griezumu vai tieši raksta kopīgā `@buf.ByteBuf` un gaida atbildi
- `with_exclusive(f)` / `pump_once()` / `wait_tx_idle(timeout_ms?)`: ekskluzīva darījuma vārta kontrole, viena soļa kadru ieplūde un nosūtīšana, kā arī gaidīšana, līdz rakstīšanas rinda ir brīva
- `auto_pipeline_enabled()` / `flush_count()` / `inflight_length()` / `is_idle()` / `is_closed()` / `fail_all(err)` / `transport()`: caurules stāvokļa pārbaude un kļūdu seku novēršana

### Savienojumu krātuve un kļūdu klasifikācija

- `Pool(is_closed~, close_conn~, closed_error~)`: pēc atslēgas atkārtoti izmantojamu savienojumu krātuve, kas nodrošina `acquire(key, open)`, `get_if_live(key)`, `invalidate(key)`, `close_all()`, `is_closed()`, `length()`
- `BoundedPool(max_size?, acquire_timeout_ms?, open~, is_healthy~, close_conn~, closed_error~, timeout_error?)`: uz semaphoriem balstīta ierobežota savienojumu aizdošanas un atgriešanas krātuve, kas atbalsta veselības pārbaudi atgriešanas laikā un metodes `with_conn(f)`, `idle_count()`, `total_count()`, `is_closed()`, `close()`
- `classify_error(err)` un `ErrKind` (`Closed`, `Timeout`, `Transport(String)`, `Other`): zemākā līmeņa kļūdas iedala vienotās kļūdu kategorijās

Sākotnējo kodu un testus skatīt: [conn](https://github.com/anydb-run/api/tree/main/conn).
