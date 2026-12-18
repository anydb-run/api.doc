# conn

Inneall nascanna bunúsach a roinntear idir PostgreSQL agus Valkey, a sholáthraíonn píobáin Leader-Follower le comhtháthú micreathrátaí lán-dhúbailte, poll taisce aonair ar bhonn eochair, agus poll nascanna le seicheamh teoranta.

Cuimsítear léamh agus scríobh socéad lán-dhúbailte, comhtháthú scríbhneoireachta asionraigh, sguabadh buaice le `@rt.pause()`, díchódú agus dáileadh freagarthaí Leader-Follower, cúlú agus léim comhghluaiseachta, agus geata tráchtála eisiach laistigh den phacáiste céanna, ionas gur féidir le cliant prótacail uachoireachtach díriú ar anailís frámaí agus ar an tsraith chiall. Tá bufer léitheoireachta srutha sleamhnaithe bunleibhéil `ReadBuf` suite in [buf](https://github.com/anydb-run/api/tree/main/buf).

## Samplaí úsáide

Iontráil i `moon.pkg`:

```moonbit
import {
  "anydb/api/conn",
}
```

Tóg píobán ginearálta lán-dhúbailte bunaithe ar an tsraith iompair agus ar aistritheoirí códaithe/díchódaigh an phrótacail, agus athúsáid nascanna de réir seoltaí nód sa pholl nascanna:

```moonbit
// Oiriúnú prótacail shrutha frámaí iarratas agus freagra trí Codec
let pipe = @conn.Pipeline(
  transport,
  codec,
  closed_error=() => ClosedErr,
  map_net_error=err => TransportErr(err.message()),
)

// Feidhmiú comhghluaiseachta lán-dhúbailte; comhtháthaítear scríbhneoireachtaí iarratás comharsanacha go huathoibríoch ina micreathrátaí
let reply = pipe.execute(wire_bytes, req)

// Taisceann nascanna de réir seolta; nuair a dhéantar an chéad nasc comhghluaiseachta, comhtháthaítear iad go huathoibríoch ina n-ascaill aonair
let pool = @conn.Pool(
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  closed_error=() => ClosedErr,
)
let client = pool.acquire("127.0.0.1:6379", () => connect_node())
```

## Dearadh agus feidhmíocht

- Comhtháthú micreathrátaí scríbhneoireachta: faoi gheata eascaine scríbhneoireachta, taisceann na frámaí atá le seoladh ar dtús agus úsáidtear `@rt.pause()` chun an slisne sceidealaithe micreathascail reatha a fhágáil; comhtháthaítear na teachtaireachtaí a chuireann comhghluaiseachtaí den chéad bhabhta isteach ina scríbhneoireacht aonair. Tá teorainn leis de réir `WRITE_COALESCE_LIMIT`, rud a laghdaíonn glao córais agus iomaíocht dul ar aghaidh agus ar ais ag an am rite.
- Comhchuibheáil léitheoireachta Leader-Follower: ag an nóiméad céanna, ní léann ach comhghluaiseacht threorach amháin an sruth iompair; seoltar na teachtaireachtaí de réir a chéile chuig an iarratas ar bharr an tsraithe nó léimtear iarratais a cúlraíodh cheana. Sula gcríochnaítear nó a fhoirceannann an comhghluaiseacht, cuireadh an chéad cheann eile atá ag fanacht ar ais, rud a chuireann cosc ar chomhthimpiste idir léitheoirí agus ar mhíshuíomh sa phíobán.
- Geata eisiach tráchtála: cuireann `with_exclusive` bac ar iarratais ghnáthchomhghluaiseachta ina dhiaidh go dtí go gcomhchuibheofar an tráchtáil nó an oibríocht bhuaice, rud a chuireann cosc ar scríbhneoireacht comhghluaiseachtaí eile dul isteach i sruth na tráchtála.

## Míniú ar na comhéadain

### Aistritheoirí prótacail agus píobáin lán-dhúbailte

- `Codec[Req, Resp]` agus `StepResult[Resp]`: trí `feed`, `step` agus `on_fatal`, scarann sé ionchur bínéiseach inmheánach ó chinneadh críochnaithe iarratais; cuimsíonn `StepResult` `NeedMore`, `Done(Resp)`, `Failed(Error)`
- `Pipeline(transport, codec, closed_error~, map_net_error~, coalesce_limit?)`: cruthaíonn sé píblíne ceangail dhá-threoch
- `execute(wire, req, timeout_ms?, bypass_tx_gate?)` / `execute_with(encode_into, req, timeout_ms?, bypass_tx_gate?, on_flushed?)`: seolann sé sleamhnán baithe nó scríobhann sé go díreach isteach sa `@buf.ByteBuf` comhroinnte agus fanann sé leis an bhfreagra
- `with_exclusive(f)` / `pump_once()` / `wait_tx_idle(timeout_ms?)`: riailtús eisiach, pumpáil frámaí seolta i gcéim amháin agus fanacht go mbeidh an scuaine scríobha sásta
- `auto_pipeline_enabled()` / `flush_count()` / `inflight_length()` / `is_idle()` / `is_closed()` / `fail_all(err)` / `transport()`: seiceáil stádais na píblíne agus conbhreithiú teip

### Sraith cheangail agus rangú earráidí

- `Pool(is_closed~, close_conn~, closed_error~)`: sraith cheangail aon-eitilte de réir eochair, a sholáthraíonn `acquire(key, open)`, `get_if_live(key)`, `invalidate(key)`, `close_all()`, `is_closed()`, `length()`
- `BoundedPool(max_size?, acquire_timeout_ms?, open~, is_healthy~, close_conn~, closed_error~, timeout_error?)`: sraith cheangail eirigh agus fiúgha teoranta bunaithe ar shiombail, a thacaíonn le seiceáil sláinte ar fhíogha agus le `with_conn(f)`, `idle_count()`, `total_count()`, `is_closed()`, `close()`
- `classify_error(err)` agus `ErrKind` (`Closed`, `Timeout`, `Transport(String)`, `Other`): a aicmíonn earráidí ísleibhéil i dcatagóirí earráidí aontaithe

Féach ar an bhfoinse agus ar na tástálacha i [conn](https://github.com/anydb-run/api/tree/main/conn).
