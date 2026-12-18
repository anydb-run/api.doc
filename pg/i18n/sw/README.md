# pg

Kiyaya cha PostgreSQL cha asynchronous kilichoandikwa kwa MoonBit pekee, kinachotumia mabomba ya pamoja na tabaka la usafirishaji ili kuunga mkono madhumuni ya Wasm-GC ya Native na `cloudflare:sockets` ya Cloudflare Workers.

Hunaunga mkono uthibitishaji wa SCRAM-SHA-256 / MD5 / maandishi ya kawaida, uboreshaji wa Direct TLS na StartTLS, maombi ya bomba yanayoendelea kwa wakati mmoja, `with_tx` ya kipekee inayorejesha kiotomatiki, akiba ya sentensi zilizotayarishwa mapema yenye ukomo uliowekwa kwa kutumia `@lru.Lru`, kuunganisha maombi ya sentensi zilizotayarishwa mapema yanapokosekana akibani kwa safari moja, njia ya arifa za asynchronous ya `LISTEN` / `NOTIFY`, hifadhi ya viungo yenye ukomo (`Pool`), na uhamishaji wa kushindwa pamoja na kujenga viungo kwa kufuatilia kati ya washirika kadhaa (`PeerClient` na `ReadOnly`).

## Mfano wa matumizi

Ingiza katika `moon.pkg`:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

Unganisha na PostgreSQL ya kifaa kimoja kwa kutumia mstari wa muunganisho, kisha utekeleze maombi na maamuzi kwa wakati mmoja:

```moonbit
// Jenga usanidi kwa kutumia URI na utumie with_client kuitunza na kufunga kiotomatiki
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // Tumia upya bomba ndani ya muunganisho mmoja na kupata akiba ya sentensi zilizotayarishwa mapema
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // Muamala wa kipekee: iwapo funksi itatoa hitilafu au itakataliwa kwa njia ya asynchronous, `protect_from_cancel` itatumie ROLLBACK
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

Wezesha urejeshaji wa njia wenye uwezo wa juu na kujaribu ten

```moonbit
// Inasaidia kuchanganua mfululizo wa kiungo cha nodi nyingi zilizotenganishwa kwa koma na uunganishaji wa hedji
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // read_only() imefunga kiolesura cha Executor; ukitengwa wa mtiririko, inafanya failover na kujaribu tena kwa usalama
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // Ombi la kuandika halijaribiwi kimyakimya baada ya kuvunjika kwa uunganisho
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## Muundo wa njia za kuboresha utendaji

- Ushiriki wa [conn](https://github.com/anydb-run/api/tree/main/conn) `Pipeline` ya kukusanya kwa mikusanyiko midogo kwa mwelekeo mwingi (`auto_pipeline` imefunguliwa kwa chaguo-msingi, inaweza kurekebishwa au kuzimwa kwa `auto_pipeline` na `auto_pipeline_limit`): ombi zinazotokea kwa wakati mmoja kwenye kiungo kilekile hupangwa na kuandikwa kama mikusanyiko midogo, huku majibu yakirejesheka kwa mpangilio wa mstari ndani ya coroutine za usomaji za Leader-Follower
- Kughairi ombi nje ya mtiririko na uwezo wa ufuatiliaji: `Client` hurekodi `BackendKeyData` katika hatua ya handshake, na inaweza kutuma `CancelRequest` kupitia `cancel_query()` ili kuzima ombi zilizoelewa kwenye seva; inasaidia kughairi kwa muda kupitia `cancel_on_timeout` na kiungo cha `on_query` kirekodi muda wa utekelezaji wa SQL
- `COPY` uanukuu na uutoaji wa mtiririko: kwa njia ya chaneli ya kipekee, inaruhusu kuandika kwa mkongano kwa `copy_in` na kutolea kwa kila fremu kwa callback ya `copy_out`, pamoja na puli ya vifungo vilivyo na kikomo `Pool` ili kutengeneza vitendo vya pamoja
- `@lru.Lru` kumbukumbu ya sentensi zilizotayarishwa tayari, uchafuzi wa safu za matokeo ya binari na kuipeleka mara moja: SQL yenye umbo sawa huhifadhiwa kwenye kumbukumbu kwa vipande vya OID ya vigezo kwa mikono ya sentensi zilizotayarishwa; wakati kuingizwa kwenye kumbukumbu kwa mara ya kwanza, `result_formats` huandaliwa kwa awali kulingana na `@pg_proto.supports_binary_result`, wakati kumbukumbu inafikia na kutengwa, safu zenye uwezo wa asili wa uchafuzi wa binari zinahitaji umbo la matokeo ya binari huku safu za `type_map` ya kipekee au tarehe na wakati zikibaki umbo la maandishi; wakati wa kuanza baridi kwa ushirikiano kwa SQL sawa, inajiunga vyoandishi vya utayarisho mwa awali kupitia `@rt.Waiter`; wakati kumbukumbu inapatizwa, ujumbe wa `Close(S)` unajiunga na kuzungushwa mara moja la sentensi mpya
- Ulinzaji wa hali ya vitendo: kuzuia kutuma `BEGIN`, `COMMIT`, `ROLLBACK` nyekundu nje ya `with_tx`; wakati tukio la kutozalishika linatokea ndani ya `with_tx` au `@rt.race` ya nje inakiella, inarudisha `ROLLBACK` eneo la sio-kiella

## Maelezo ya Kikikuu

### Mpangilio na Mteja wa Kompyuta Moja

- `Config::from_url(url)`: uchambuzi wa string ya mwingiano wa `postgres://` / `postgresql://`, inaruhusu `sslmode` (`prefer` / `allow` inaweza `tls_optional`, inaposimamishwa na seva TLS inarudi kwa ukanda; `require` / `verify-*` inahitaji TLS), `sslrootcert`, `sslnegotiation=direct`, `application_name`, `connect_timeout` na `auto_pipeline`; `Config` pia inaruhusu `cancel_on_timeout`, `on_query`, `query_timeout_ms`, `stmt_cache_capacity` na mpangilio wa `dialer`
- `Client`: `connect(conf)`, `connect_with(tr, conf)`, `with_client(conf, f)`, `query`, `query_one`, `query_scalar`, `exec`, `simple_query`, `with_tx`, `ping()`, `copy_in`, `copy_out`, `backend_key`, `cancel_query`, `auto_pipeline_enabled`, `flush_count`, `is_idle()`, `is_closed()`, `in_transaction()`, `transaction_status()`, `server_parameter(name)`, `next_notification()`, `try_next_notification()`, `take_notices()`, `set_type_decoder`, `close()`, `close_graceful()`
- `Notification`: muundo wa taarifa asinkroni, unayojumuisha `pid`, `channel`, `payload`
- `Pool` / `PoolConfig` / `with_pool(conf, f)`: puli ya vifungo asinkroni vilivyo na kikomo iliyomo kwenye semaphore, inaruhusu `with_conn`, `with_tx`, `idle_count()`, `total_count()`, `is_closed()`, `close()` na kutekeleza `Executor`
- `Executor`, `Tx`, `QueryResult`, `Row`: Upande wa kutekeleza `Executor` unahitaji tu kutoa `query` na `simple_query`; `query_one` na `exec` zinatolewa kwa utekelezaji chaguo-msingi zinazosimama juu ya `query`

### Wateja wa usawa wenye upatikanaji wa juu na aina za hitilafu

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`: Kwa kutumia `node : Config` inarejea kutumia kiolezo cha usanidi wa nodi mmoja, na kuunganisha mkusanyiko wa nodi za usawa na vigezo vya kurudi nyuma na kuzuia, zikiandaliwa na [peer](https://github.com/anydb-run/api/tree/main/peer)
- `PeerClient`: `connect(conf)`, `with_peer(conf, f)`, `read_only()`, `exec`, `query`, `query_one`, `query_scalar`, `simple_query`, `with_tx`, `ping()`, `active_peer()`, `is_closed()`, `reconnect()`, `close()`
- `ReadOnly`: Hutekeleza `Executor` kwa ajili ya upangaji wa kusoma tu na kutoa `query_scalar`, ili mfumo wa hifadhidata ubadilishe kati ya nodi chini za usawa au mfumo mkuu uleule
- `PgError`: `Transport(String)`, `Protocol(String)`, `Auth(String)`, `Server(@pg_proto.ServerError)`, `Decode(String)`, `Timeout`, `Closed`, zinatoa mbinu za `is_transport()` na `message()`

Mfumo wa utambuzi na ufafanuzi wa utaratibu wa chini unapatikana katika [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto).

## Majaribio ya ndani ya kontena

Faida ina mazingira ya majaribio ya PostgreSQL SCRAM-SHA-256 yenye nodi mbili; tazama [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml). Weka `ANYDB_LIVE_DOCKER=1` na uendeshe `moon test --target native pg` ili kutekeleza majaribio ya ujumuishaji ya mwisho-hadi-mwanzo kwa hifadhidata halisi.
