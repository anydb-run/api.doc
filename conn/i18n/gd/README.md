# conn

Inneal ceangail bunaiteach a tha air a cho-roinn eadar PostgreSQL agus Valkey, a toiseach air pìob Leader-Follower dà-ghnìomhach le co-aonadh beag-bhuidhne, pool cache le "single-flight" a rèir iuchair airson cruthachadh ceangail, agus pool ceangail crìochnaichte le semafoir.

Cuirear leughadh is sgrìobhadh socket dà-ghnìomhach, co-aonadh sgrìobhaidh asioncronach, sguabadh-bhuidhne le `@rt.pause()`, de-chòdachadh agus sgaoileadh freagairtean Leader-Follower, leigeil seachad cùis-sguirteachaidh cho-shìnte, agus geata cùis-ghnìomhachaidh eòlach anns an aon phasgan, gus am faod luchd-ceangail phròtacalan aig an ìre àrd fòcas a chur air deasachadh fhrèamaichean agus an t-sreath semantach. Tha am bufer leughaidh sruthach sleamhnachaidh aig an ìre ìosal, `ReadBuf`, suidhichte ann an [buf](https://github.com/anydb-run/api/tree/main/buf).

## Eisimpleir cleachdaidh

Thoir a-steach ann am `moon.pkg`:

```moonbit
import {
  "anydb/api/conn",
}
```

Tog pìob ghinearalta dà-ghnìomhach stèidhichte air an t-sreath-tionndaidh agus air eadar-aghaidh de-chòdachaidh phròtacal, agus ath-chleachd ceanglaichean a rèir seòladh nòd ann am pool ceangail:

```moonbit
// Cleachd Codec gus pròtacal sruthan fhrèamaichean iarrtais agus freagairt a cho-fhreagairt
let pipe = @conn.Pipeline(
  transport,
  codec,
  closed_error=() => ClosedErr,
  map_net_error=err => TransportErr(err.message()),
)

// Dèan co-sheirm dà-ghnìomhach; co-aonaich iarrtasan ri taobh a chèile gu fèin-obrachail ann am beag-bhuidhannan mus tèid an sgrìobhadh
let reply = pipe.execute(wire_bytes, req)

// Cache ceanglaichean a rèir seòlaidh; nuair a thèid a' chiad cheangal a dhèanamh co-shìnte, co-aonaich iad gu fèin-obrachail le "single-flight"
let pool = @conn.Pool(
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  closed_error=() => ClosedErr,
)
let client = pool.acquire("127.0.0.1:6379", () => connect_node())
```

## Dealbhadh agus coileanadh

- Co-aonadh sgrìobhaidh beag-bhuidhne: fo gheata eas-aonta sgrìobhaidh, stòraich na frèamaichean a tha ri chur an toiseach agus cleachd `@rt.pause()` gus an earrann phlanaidh mhicreothasg an-dràsta fhàgail; cuir na puist a chuir co-rionnagan co-shìnte den aon chuairt còmhla ann an aon sgrìobhadh. Tha an uachdar fo chuingealachadh `WRITE_COALESCE_LIMIT`, agus lùghdaichidh seo gairmean siostaim agus turasan eadar-obrachaidh aig àm ruith oirbh
- Co-aonadh leughaidh Leader-Follower: aig aon àm, cha leugh ach aon cho-rionnag "màrail" an t-sruth tionndaidh; cuiridh i na puist an toiseach don iarrtas aig mullach na sgioba, no leim i thairis air iarrtasan a chaidh a chur às. Mus tèid i seachad no a-mach, dùisgidh i an ath neach a tha a' feitheamh, gus farpais eadar leughadairean co-shìnte agus mì-cho-shheirm sa phìob a sheachnadh
- Geata cùis-ghnìom eòlach: tha `with_exclusive` a’ cur bacadh air iarrtasan co-shìnte àbhaisteach a leanas gus an tèid a’ chùis-ghnìom no an obrachadh bàtchaidh a choileanadh, gus casg a chur air sgrìobhaidhean bho chò-rèiteachan eile a dhol a-steach do shruth na cùis-ghnìom

## Mìneachadh air an eadar-aghaidh

### Adapteair pròtacail agus pìob dà-ghnìomhach

- `Codec[Req, Resp]` agus `StepResult[Resp]`: tro `feed`, `step` agus `on_fatal`, tha iad a’ dealachadh ion-chur dàta-bhinnnaichte pàirtichte bho dhearbhadh gun deach an t-iarrtas a chrìochnachadh; tha `StepResult` a’ gabhail a-steach `NeedMore`, `Done(Resp)` agus `Failed(Error)`
- `Pipeline(transport, codec, closed_error~, map_net_error~, coalesce_limit?)`: cruthaicheas e pìob ceangail dà-ghnìomhach
- `execute(wire, req, timeout_ms?, bypass_tx_gate?)` / `execute_with(encode_into, req, timeout_ms?, bypass_tx_gate?, on_flushed?)`: cuiridh iad seòrsa-bhìodan a-steach no sgrìobhaidh iad gu dìreach chun `@buf.ByteBuf` co-roinnte agus feitheas iad ris an fhreagairt
- `with_exclusive(f)` / `pump_once()` / `wait_tx_idle(timeout_ms?)`: geata cùis-ghnìom eòlach, pumpadh aon-cheum airson frèamaichean a phutadh, agus feitheamh gus am bi an t-sgioba-sgrìobhaidh falamh
- `auto_pipeline_enabled()` / `flush_count()` / `inflight_length()` / `is_idle()` / `is_closed()` / `fail_all(err)` / `transport()`: sgrùdadh air staid a’ phìobair agus co-aonadh ann an suidheachadh fàilligeadh

### Cruach cheangail agus seòrsachadh mearachdan

- `Pool(is_closed~, close_conn~, closed_error~)`: cruach cheangail a chleachdas ceanglaichean a-rithist a rèir iuchair, a’ toirt seachad `acquire(key, open)`, `get_if_live(key)`, `invalidate(key)`, `close_all()`, `is_closed()` agus `length()`
- `BoundedPool(max_size?, acquire_timeout_ms?, open~, is_healthy~, close_conn~, closed_error~, timeout_error?)`: cruach cheangail bheanta stèidhichte air semaphore, a’ toirt taic do sgrùdadh slàinte nuair a thèid ceangal a thilleadh agus do `with_conn(f)`, `idle_count()`, `total_count()`, `is_closed()` agus `close()`
- `classify_error(err)` agus `ErrKind` (`Closed`, `Timeout`, `Transport(String)`, `Other`): seòrsaichidh iad mearachdan ìre-ìosal gu seòrsaichean mearachd aonaichte

Faic [conn](https://github.com/anydb-run/api/tree/main/conn) airson an còd tùsail agus na deuchainnean.
