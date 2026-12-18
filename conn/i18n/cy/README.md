# conn

Peiriant cysylltiad sylfaenol a rennir rhwng PostgreSQL a Valkey, sy'n darparu piblinell Leader-Follower dwyffordd gyda chydblethu micro-grwpiau, pool cysylltiad sy'n defnyddio un-flig ar gyfer allweddi, a phool cysylltiad semaphore cyfyngedig.

Mae darllen a chysylltiad soced dwyffordd, cydblethu ysgrifennu asincronaidd, llwchio grŵp gyda `@rt.pause()`, dadcodio a dosbarthu ymatebion Leader-Follower, neilltuo atal cydamserol, a rheolwr unigolion transactiynau i un pecyn, gan roi cyfle i gleientiaid protocol haen uwch ganolbwyntio ar ddehongli fframiau a'r haen semantig. Mae'r buffer darllen llif llithriadol sylfaenol `ReadBuf` wedi'i leoli yn [buf](https://github.com/anydb-run/api/tree/main/buf).

## Enghraifdefnydd

Mewnfuddiwch yn `moon.pkg`:

```moonbit
import {
  "anydb/api/conn",
}
```

Adeiladu piblinell dwyffordd gyffredinol ar sail haen drosglwyddo a phwydydd addasu codio/decodio protocol, ac aildddefnyddio cysylltiadau yn y pool yn ôl cyfeiriad y nod:

```moonbit
// Addasu protocol llif fframiau gofynion ac ymatebion drwy Codec
let pipe = @conn.Pipeline(
  transport,
  codec,
  closed_error=() => ClosedErr,
  map_net_error=err => TransportErr(err.message()),
)

// Gweithredu dwyffordd a chydserol; mae'n cydblethu ysgrifennu gofynion cyfagos yn awtomatig mewn micro-grwpiau o fewn y system
let reply = pipe.execute(wire_bytes, req)

// Cadw cysylltiadau yn y cache yn ôl cyfeiriad; mae'r cysylltiad cyntaf cydamserol yn cael ei gydblethu'n unigol yn awtomatig
let pool = @conn.Pool(
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  closed_error=() => ClosedErr,
)
let client = pool.acquire("127.0.0.1:6379", () => connect_node())
```

## Dyluniad a Pherfformiad

- Cydblethu ysgrifennu micro-grŵp: o dan y drws cyfnewid ysgrifennu, cadw fframiau i'w anfon yn y cache ac yna defnyddio `@rt.pause()` i roi'r darn amserlen micro-dasg presennol i fyny; yna cydosod negeseuon a gyflwynwyd gan gorutinau cydamserol yr un rownd i un ysgrifennu, gyda'r terfyn uchaf yn cael ei reoleiddio gan `WRITE_COALESCE_LIMIT`, gan leihau galwadau system a throiadau rhyngweithio ag yr amserlen ymylol
- Cyfuniad darllen Leader-Follower: ar unrhyw adeg, dim ond un corutina arweinydd sy'n darllen y llif trosglwyddo; mae'n anfon data yn dilynol i'r gofyniad ar ben y pecyn neu'n neilltuo gofynion a ganslwyd, ac yn ysgogi'r nesaf sy'n aros cyn cwblhau neu adael, gan osgoi cystadleuaeth gydamserol rhwng darllenwyr a chymhlygru'r piblinell
- Rheolwr unigolion transactiynau: mae `with_exclusive` yn rhwystro gofynion cydamserol arferol nes bod y transactiwn neu'r gweithrediad grŵp wedi cyfuno, gan atal ysgrifennu corutinau eraill rhag cymysgu â'r llif transactiwn

## Esboniad Rhyngwyneb

### Pwydydd Protocol a Phiblinell Dwyffordd

- `Codec[Req, Resp]` a `StepResult[Resp]`: drwy `feed`, `step`, ac `on_fatal`, mae'n gwahanu mewnbwn binwyr wedi'i rannu'n ddarnau o benderfyniad cwblhau gofyniad; mae `StepResult` yn cynnwys `NeedMore`, `Done(Resp)`, a `Failed(Error)`
- `Pipeline(transport, codec, closed_error~, map_net_error~, coalesce_limit?)`：Creu pibell gysylltiad dwyochrog llawn
- `execute(wire, req, timeout_ms?, bypass_tx_gate?)` / `execute_with(encode_into, req, timeout_ms?, bypass_tx_gate?, on_flushed?)`：Cyflwyno darnau bait neu ysgrifennu'n uniongyrchol i'r `@buf.ByteBuf` cydweithredol a disgwyl am ymateb
- `with_exclusive(f)` / `pump_once()` / `wait_tx_idle(timeout_ms?)`：Gatâ gweithrediad eithriadol, pumpeiddio ffrâm yn un cam, a disgwyl nes bod y walen ysgrifennu'n wag
- `auto_pipeline_enabled()` / `flush_count()` / `inflight_length()` / `is_idle()` / `is_closed()` / `fail_all(err)` / `transport()`：Gwiriadau cyflwr y pibell a chasglu methiannau

### Cronfa gysylltiadau a dosbarthiad gwallau

- `Pool(is_closed~, close_conn~, closed_error~)`：Cronfa gysylltiadau single-flight ar sail allwedd, sy'n darparu `acquire(key, open)`, `get_if_live(key)`, `invalidate(key)`, `close_all()`, `is_closed()`, `length()`
- `BoundedPool(max_size?, acquire_timeout_ms?, open~, is_healthy~, close_conn~, closed_error~, timeout_error?)`：Cronfa gysylltiadau ffiniedig sy'n seiliedig ar semaffor, sy'n cefnogi gwiriadau iechyd wrth adfer a `with_conn(f)`, `idle_count()`, `total_count()`, `is_closed()`, `close()`
- `classify_error(err)` a `ErrKind`（`Closed`, `Timeout`, `Transport(String)`, `Other`）：Dosbarthu gwallau islaw i gategori gwall unffurf

Gweler y cod ffynhonnell a'r profion yn [conn](https://github.com/anydb-run/api/tree/main/conn).
