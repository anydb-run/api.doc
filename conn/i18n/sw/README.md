# conn

Injini ya kiwango cha chini ya kuunganisha inayoshirikiwa kati ya PostgreSQL na Valkey; inatoa bomba la Leader-Follenorwa la kuunganisha mikusanyiko midogo ya bidireksheni, hifadhi ya kumbukumbu ya muunganisho kwa kitufe peke yake, na hifadhi ya viungo yenye kikomo cha semafora.

Hujumuisha katika kifurushi kimoja uwasilishaji na usomaji wa soketi za bidireksheni, uunganishaji wa maandishi ya asinkroni, uwasilishaji wa vikundi kwa `@rt.pause()`, utenganishaji na usambazaji wa majibu ya Leader-Follower, kupita maombi yaliyotenguliwa kwa wakati mmoja, na udhibiti wa pekee wa maamuzi; hivyo wateja wa itifaki za tabaka la juu huzingatia uchanganuzi wa fremu na tabaka la maana. Hifadhi ya kusoma mtiririko inayotembea ya kiwango cha chini, `ReadBuf`, iko katika [buf](https://github.com/anydb-run/api/tree/main/buf).

## Mfano wa matumizi

Weka katika `moon.pkg`:

```moonbit
import {
  "anydb/api/conn",
}
```

Jenga bomba la jumla la bidireksheni kwa kutumia tabaka la uwasilishaji na adapter ya uandishiwa na utenganishaji wa itifaki, kisha tumia tena viungo kulingana na anwani ya nodi ndani ya hifadhi ya viungo:

```moonbit
// Inarekebisha mtiririko wa fremu za maombi na majibu kwa kutumia Codec
let pipe = @conn.Pipeline(
  transport,
  codec,
  closed_error=() => ClosedErr,
  map_net_error=err => TransportErr(err.message()),
)

// Kutekeleza kwa wakati mmoja kwa bidireksheni; ndani, maandishi ya maombi yanayofuatana hupangwa kiotomatiki katika mikusanyiko midogo
let reply = pipe.execute(wire_bytes, req)

// Viungo vinahifadhiwa kumbukumbu kwa anwani; muunganisho wa kwanza wa wakati mmoja hujumuishwa kiotomatiki
let pool = @conn.Pool(
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  closed_error=() => ClosedErr,
)
let client = pool.acquire("127.0.0.1:6379", () => connect_node())
```

## Ubunifu na utendaji

- Uunganishaji wa mikusanyiko midogo ya kuandika: chini ya mlango wa kuzuia maandishi, fremu zinazotarajiwa kuliandikwa hupangwa kumbukumbu kwanza, kisha `@rt.pause()` hutumika kuachana na kipande cha sasa cha upangaji wa kazi ndogo; ujumbe uliwasilishwa na koorutini zinazofanya kazi kwa wakati mmoja katika mzunguko mmoja hupangwa kuwa maandishi ya mara moja; kikomo hiki kinadhibitiwa na `WRITE_COALESCE_LIMIT`, na hivyo kupunguza mialiko ya mfumo na safari za mawasiliano katika wakati wa uendeshaji wa ukingo
- Ukusanyaji wa usomaji kwa Leader-Follower: wakati mmoja, koorutini moja tu ya kiongozi husoma mtiririko wa uwasilishaji na kuutumia kwa mpangilio kwa ombi linaloongoza safu au kupita ombi lililotenguliwa; kabla ya kukamilisha au kutoka, inamwamsha msubiri anayefuata, na hivyo kuepuka ushindani kati ya wasomaji na kupotoka kwa bomba
- Udhibiti wa maamuzi ya pekee: `with_exclusive` huzuia maombi ya kawaida yanayofuata hadi maamuzi au operesheni ya kikundi ikamilike, na kuzuia maandishi ya koorutini nyingine kuchanganyika katika mtiririko wa maamuzi

## Maelezo ya kiolesura

### Adapter ya itifaki na bomba la bidireksheni

- `Codec[Req, Resp]` na `StepResult[Resp]`: hutenganisha inputi ya binary iliyogawanywa na uamuzi wa kukamilika kwa ombi kupitia `feed`, `step`, na `on_fatal`; `StepResult` inajumuisha `NeedMore`, `Done(Resp)`, `Failed(Error)`
- `Pipeline(transport, codec, closed_error~, map_net_error~, coalesce_limit?)`: huunda bomba la muunganisho wa bidireksheni
- `execute(wire, req, timeout_ms?, bypass_tx_gate?)` / `execute_with(encode_into, req, timeout_ms?, bypass_tx_gate?, on_flushed?)`: huwasilisha sehemu ya byte au kuandika moja kwa moja katika `@buf.ByteBuf` inayoshirikiwa, kisha kusubiri jibu
- `with_exclusive(f)` / `pump_once()` / `wait_tx_idle(timeout_ms?)`: udhibiti wa maamuzi ya pekee, kusukuma fremu moja kwa moja, na kusubiri safu ya maandishi iwe huru
- `auto_pipeline_enabled()` / `flush_count()` / `inflight_length()` / `is_idle()` / `is_closed()` / `fail_all(err)` / `transport()`: hupima hali ya bomba na kurekebisha hitilafu

### Hifadhi ya viungo na uainishaji wa hitilafu

- `Pool(is_closed~, close_conn~, closed_error~)`: hifadhi ya viungo inayotumia kila kitufe kuunganisha upya; hutoa `acquire(key, open)`, `get_if_live(key)`, `invalidate(key)`, `close_all()`, `is_closed()`, `length()`
- `BoundedPool(max_size?, acquire_timeout_ms?, open~, is_healthy~, close_conn~, closed_error~, timeout_error?)`: hifadhi ya viungo yenye kikomo inayotegemea semafora na kuikopesha; inasaidia ukaguzi wa afya wa viungo vinavyorudishwa pamoja na `with_conn(f)`, `idle_count()`, `total_count()`, `is_closed()`, `close()`
- `classify_error(err)` na `ErrKind` (`Closed`, `Timeout`, `Transport(String)`, `Other`): huainisha hitilafu za kiwango cha chini katika kategoria zilizounganishwa za hitilafu

Msimbo chanzo na majaribio viko katika [conn](https://github.com/anydb-run/api/tree/main/conn).
