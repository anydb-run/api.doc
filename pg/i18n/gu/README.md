# pg

શુદ્ધ MoonBit માં અમલીકરણ કરેલો અસિંક્રોનસ PostgreSQL ક્લાયન્ટ, શેર્ડ પાઇપલાઇન અને ટ્રાન્સપોર્ટ લેયરના આધારે Native અને Cloudflare Workers `cloudflare:sockets` Wasm-GC ટાર્ગેટને સપોર્ટ કરે છે.

SCRAM-SHA-256 / MD5 / સાદા ટેક્સ્ટ પ્રમાણીકરણ, Direct TLS અને StartTLS અપગ્રેડ, સમવર્તી પાઇપલાઇન વિનંતીઓ, `with_tx` એક્સક્લુઝિવ ઑટો-રોલબેક ટ્રાન્ઝેક્શન, `@lru.Lru` આધારિત નિશ્ચિત ક્ષમતાનું પૂર્વ-કમ્પાઇલ્ડ સ્ટેટમેન્ટ કેશ, સિંગલ રાઉન્ડ-ટ્રિપ કેશ મિસ પર પૂર્વ-કમ્પાઇલ્ડ મર્જિંગ, `LISTEN` / `NOTIFY` અસિંક્રોનસ નોટિફિકેશન ચેનલ, બાઉન્ડેડ કનેક્શન પૂલ (`Pool`) અને મલ્ટિ-પીયર ફેઇલઓવર તથા હેજ્ડ કનેક્શન સ્થાપન (`PeerClient` અને `ReadOnly`) ને સપોર્ટ કરે છે.

## વપરાશ ઉદાહરણ

`moon.pkg` માં આયાત કરો:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

કનેક્શન સ્ટ્રિંગ દ્વારા સિંગલ-નોડ PostgreSQL સાથે જોડાઈને સમવર્તી ક્વેરીઓ અને ટ્રાન્ઝેક્શન ચલાવો:

```moonbit
// URI દ્વારા કોન્ફિગ બનાવો અને with_client નો ઉપયોગ કરીને સ્વયંસંચાલિત બંધનું સંચાલન કરો
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // એક જ કનેક્શનમાં સમવર્તી પાઇપલાઇન પુનઃઉપયોગ અને પૂર્વ-કમ્પાઇલ્ડ કેશ હિટ
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // એક્સક્લુઝિવ ટ્રાન્ઝેક્શન: ફંક્શન ભૂલ ફેંકે અથવા અસિંક્રોનસ કેન્સલેશનનો સામનો કરે ત્યારે protect_from_cancel દ્વારા ROLLBACK મોકલો
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

મલ્ટિ-પીયર PostgreSQL નોડ્સ માટે હાઈ-એવેલેબિલિટી રાઉટિંગ અને રીડ-ઓન્લી રીટ્રાય સક્ષમ કરો:

```moonbit
// કોમા-સેપરેટેડ મલ્ટિ-નોડ કનેક્શન સ્ટ્રિંગ પાર્સિંગ અને હેજ્ડ કનેક્શન સ્થાપનને સપોર્ટ કરે છે
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // read_only() એ Executor ઇન્ટરફેસને લપેટે છે; ટ્રાન્સપોર્ટ ડિસ્કનેક્ટ થાય ત્યારે ફેઇલઓવર કરે છે અને સુરક્ષિત રીતે ફરી પ્રયાસ કરે છે
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // રાઇટ ક્વેરીઓ કનેક્શન તૂટ્યા પછી મૌન રીતે પુનઃચલાવવામાં આવતી નથી
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## કાર્યક્ષમતા ઓપ્ટિમાઇઝેશન ડિઝાઇન

- શેર કરેલ [conn](https://github.com/anydb-run/api/tree/main/conn) `Pipeline` ફુલ-ડુપ્લેક્સ માઇક્રો-બેચ મર્જિંગ (`auto_pipeline` ડિફોલ્ટથી ચાલુ, `auto_pipeline` અને `auto_pipeline_limit` દ્વારા ટ્યુન કે બંધ કરી શકાય): એક જ કનેક્શન પરની સમવર્તી વિનંતીઓ શેડ્યુલિંગ સ્લાઇસ માઇક્રો-બેચ રાઇટ મર્જિંગ દ્વારા મોકલવામાં આવે છે, પ્રતિભાવો Leader-Follower રીડ કોરૂટિનમાં લાઇન ક્રમ પ્રમાણે ગોઠવાય છે
- આઉટ-ઓફ-બેન્ડ ક્વેરી રદ કરવી અને ઑબ્ઝર્વેબિલિટી: `Client` હેન્ડશેક તબક્કામાં `BackendKeyData` નોંધે છે, `cancel_query()` દ્વારા `CancelRequest` મોકલીને સર્વરની ધીમી ક્વેરી બંધ કરી શકાય છે, `cancel_on_timeout` સમય-આધારિત રદ કરવું અને `on_query` હૂક દ્વારા SQL સમય નોંધવાનું સમર્થન કરે છે
- `COPY` સ્ટ્રીમિંગ ઇમ્પોર્ટ/એક્સપોર્ટ: સમર્પિત ચેનલ દ્વારા સિંક્રનસ રીતે `copy_in` બેચ રાઇટ અને `copy_out` ફ્રેમ-દર-ફ્રેમ કૉલબેક આઉટપુટને સમર્થન આપે છે, બાઉન્ડેડ કનેક્શન પૂલ `Pool` સાથે સમાંતર ટ્રાન્ઝેક્શનને અલગ પાડે છે
- `@lru.Lru` પ્રીકમ્પાઇલ્ડ સ્ટેટમેન્ટ કેશ, બાઇનરી પરિણામ કૉલમ ડીકોડિંગ અને સિંગલફ્લાઇટ ડિડુપ્લિકેશન: સમાન આકારની SQL ને પેરામીટર OID પ્રમાણે શાર્ડ કરીને પ્રીકમ્પાઇલ્ડ હેન્ડલ કેશ કરે છે; પ્રથમ વખત કેશ એન્ટ્રી બનાવતી વખતે `@pg_proto.supports_binary_result` ના આધારે `result_formats` ની પૂર્વગણતરી કરે છે, કેશ હિટ પર ચલાવતી વખતે નેટિવ બાઇનરી ડીકોડિંગ ક્ષમતા ધરાવતા કૉલમ માટે બાઇનરી પરિણામ ફોર્મેટની વિનંતી કરે છે અને કસ્ટમ `type_map` અથવા તારીખ-સમય કૉલમ માટે ટેક્સ્ટ ફોર્મેટ જાળવે છે; સમાંતર કોલ્ડ સ્ટાર્ટમાં સમાન SQL માટે `@rt.Waiter` દ્વારા પ્રીકમ્પાઇલ વિનંતીઓને મર્જ કરે છે; કેશ ઇવિક્શન વખતે `Close(S)` સંદેશાને નવા સ્ટેટમેન્ટના એક જ રાઉન્ડ-ટ્રિપમાં મર્જ કરે છે
- ટ્રાન્ઝેક્શન સ્થિતિ સંરક્ષણ: `with_tx` ની બહાર નગ્ન `BEGIN`, `COMMIT`, `ROLLBACK` મોકલવાનું અટકાવે છે; `with_tx` ની અંદર અપવાદ આવે અથવા બહારથી `@rt.race` રદ થાય ત્યારે નોન-કેન્સલેબલ વિભાગમાં `ROLLBACK` પાછું મોકલે છે

## ઇન્ટરફેસ વર્ણન

### કન્ફિગરેશન અને સ્ટેન્ડઅલોન ક્લાયન્ટ

- `Config::from_url(url)`: `postgres://` / `postgresql://` કનેક્શન સ્ટ્રિંગ પાર્સ કરે છે, `sslmode` નું સમર્થન કરે છે (`prefer` / `allow` માટે `tls_optional` સેટ કરે છે, સર્વર TLS નકારે ત્યારે સાદા ટેક્સ્ટ પર પાછા ફરે છે; `require` / `verify-*` માટે TLS જરૂરી છે), `sslrootcert`, `sslnegotiation=direct`, `application_name`, `connect_timeout` અને `auto_pipeline`; `Config` વધુમાં `cancel_on_timeout`, `on_query`, `query_timeout_ms`, `stmt_cache_capacity` અને `dialer` કન્ફિગરેશનને સમર્થન કરે છે
- `Client`: `connect(conf)`, `connect_with(tr, conf)`, `with_client(conf, f)`, `query`, `query_one`, `query_scalar`, `exec`, `simple_query`, `with_tx`, `ping()`, `copy_in`, `copy_out`, `backend_key`, `cancel_query`, `auto_pipeline_enabled`, `flush_count`, `is_idle()`, `is_closed()`, `in_transaction()`, `transaction_status()`, `server_parameter(name)`, `next_notification()`, `try_next_notification()`, `take_notices()`, `set_type_decoder`, `close()`, `close_graceful()`
- `Notification`: અસિંક્રનસ નોટિફિકેશન સ્ટ્રક્ટ, જેમાં `pid`, `channel`, `payload`નો સમાવેશ થાય છે
- `Pool` / `PoolConfig` / `with_pool(conf, f)`: સેમાફોર આધારિત બાઉન્ડેડ અસિંક્રનસ કનેક્શન પૂલ, `with_conn`, `with_tx`, `idle_count()`, `total_count()`, `is_closed()`, `close()` ને સમર્થન કરે છે અને `Executor` નો અમલ કરે છે
- `Executor`、`Tx`、`QueryResult`、`Row`：`Executor` અમલીકરણ કરતાંને માત્ર `query` અને `simple_query` પૂરાં પાડવાં જરૂરી છે; `query_one` અને `exec` માટે `query` પર આધારિત ડિફૉલ્ટ અમલીકરણ પ્રદાન કરવામાં આવે છે

### ઉચ્ચ ઉપલબ્ધતાવાળા સમકક્ષ ક્લાઇન્ટ અને ત્રુટિ પ્રકારો

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)` : `node : Config` દ્વારા એક-નોડ કન્ફિગરેશન ટેમ્પ્લેટનું પુનઃઉપયોગ કરીને, સમકક્ષ નોડ સમૂહ અને બેકઓફ, હેજિંગ પ્રમાણો સાથે [peer](https://github.com/anydb-run/api/tree/main/peer) દ્વારા શેડ્યૂલ કરવામાં આવે છે
- `PeerClient` : `connect(conf)`, `with_peer(conf, f)`, `read_only()`, `exec`, `query`, `query_one`, `query_scalar`, `simple_query`, `with_tx`, `ping()`, `active_peer()`, `is_closed()`, `reconnect()`, `close()`
- `ReadOnly` : કેવળ-વાંચન રૂટિંગ માટે `Executor` અમલમાં લાવે છે અને `query_scalar` પ્રદાન કરે છે, જેથી વેરહાઉસ લોજિક સમકક્ષ સ્લેવ નોડ અથવા સમાન પ્રાથમિક ઇન્સ્ટન્સ પર સ્વિચ કરી શકે
- `PgError` : `Transport(String)`, `Protocol(String)`, `Auth(String)`, `Server(@pg_proto.ServerError)`, `Decode(String)`, `Timeout`, `Closed` — `is_transport()` અને `message()` મેથડ્સ

નીચલા સ્તરના પ્રોટોકોલનું એન્કોડિંગ અને ડિકોડિંગ માટે [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto) જુઓ.

## સ્થાનિક કન્ટેનર પરીક્ષણ

ડિરેક્ટરીમાં ડબલ-નોડ PostgreSQL SCRAM-SHA-256 પરીક્ષણ વાતાવરણ સામેલ છે, [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml) જુઓ. `ANYDB_LIVE_DOCKER=1` સેટ કરીને `moon test --target native pg` ચલાવવાથી વાસ્તવિક ડેટાબેઝનું એન્ડ-ટુ-એન્ડ ઇન્ટિગ્રેશન પરીક્ષણ થશે.
