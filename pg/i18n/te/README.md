# pg

పూర్తిగా MoonBitలో అమలు చేసిన అసింక్రనస్ PostgreSQL క్లయింట్; షేర్డ్ పైప్‌లైన్‌లు మరియు ట్రాన్స్‌పోర్ట్ లేయర్ ఆధారంగా Native తో పాటు Cloudflare Workers `cloudflare:sockets` Wasm-GC లక్ష్యాలకు మద్దతు ఇస్తుంది.

SCRAM-SHA-256 / MD5 / ప్లెయిన్‌టెక్స్ట్ ధృవీకరణ, Direct TLS మరియు StartTLS అప్‌గ్రేడ్‌లు, సమకాలిక పైప్‌లైన్ అభ్యర్థనలు, `with_tx` ప్రత్యేక స్వయంచాలక రోల్‌బ్యాక్ ట్రాన్జాక్షన్‌లు, `@lru.Lru` ఆధారిత స్థిర-కెపాసిటీ ప్రీకంపైల్డ్ స్టేట్‌మెంట్ క్యాష్, సింగిల్-రౌండ్‌ట్రిప్ క్యాష్-మిస్ ప్రీకంపైల్డ్ స్టేట్‌మెంట్ల ఫ్యూషన్, `LISTEN` / `NOTIFY` అసింక్రనస్ నోటిఫికేషన్ ఛానెల్‌లు, పరిమిత కనెక్షన్ పూల్ (`Pool`), అలాగే మల్టీ-పీర్ ఫెయిల్‌ఓవర్ మరియు కనెక్షన్ హెడ్జింగ్ (`PeerClient` మరియు `ReadOnly`)లకు మద్దతు ఇస్తుంది.

## ఉపయోగ ఉదాహరణ

`moon.pkg`లో దిగుమతి చేసుకోండి:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

కనెక్షన్ స్ట్రింగ్ ద్వారా సింగిల్-నోడ్ PostgreSQLకు కనెక్ట్ అయి, సమకాలిక క్వెరీలు మరియు ట్రాన్జాక్షన్‌లను నిర్వహించండి:

```moonbit
// URI ద్వారా కాన్ఫిగరేషన్‌ను నిర్మించి, with_client ద్వారా స్వయంచాలకంగా మూసివేతను నిర్వహించండి
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // ఒకే కనెక్షన్‌లో సమకాలిక పైప్‌లైన్ పునర్వినియోగం మరియు ప్రీకంపైల్డ్ క్యాష్ హిట్‌లు
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // ప్రత్యేక ట్రాన్జాక్షన్: ఫంక్షన్‌లో తప్పు సంభవించినప్పుడు లేదా అసింక్రనస్ రద్దీ ఎదురైనప్పుడు, protect_from_cancel ద్వారా ROLLBACK పంపండి
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

మల్టీ-పీర్ PostgreSQL నోడ్‌ల కోసం హై-అవైలబిలిటీ రూటింగ్ మరియు రీడ్-ఓన్లీ రీట్రైలను సక్రియం చేయండి:

```moonbit
// కమా వేర్డ్‌తో వేరుచేసిన మల్టీ-నోడ్ కనెక్షన్ స్ట్రింగ్‌లను పార్స్ చేయడం మరియు కనెక్షన్ హెడ్జింగ్‌కు మద్దతు
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // read_only() Executor ఇంటర్‌ఫేస్‌ను ఆవరిస్తుంది; ట్రాన్స్‌పోర్ట్ డిస్‌కనెక్ట్ అయినప్పుడు ఫెయిల్‌ఓవర్ చేసి సురక్షితంగా రీట్రై చేస్తుంది
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // రైట్ క్వెరీ డిస్‌కనెక్ట్ అయిన తర్వాత దాన్ని నిశ్శబ్దంగా మళ్లీ నిర్వహించదు
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## పనితీరు ఆప్టిమైజేషన్ డిజైన్

- షేర్డ్ [conn](https://github.com/anydb-run/api/tree/main/conn) `Pipeline` ఫుల్-డ్యూప్లెక్స్ మైక్రో-బ్యాచ్ ఫ్యూషన్ (`auto_pipeline` డిఫాల్ట్‌గా ఆన్; `auto_pipeline` మరియు `auto_pipeline_limit` ద్వారా సర్దుబాటు చేయడం లేదా ఆఫ్ చేయడం సాధ్యం): ఒకే కనెక్షన్‌పై సమకాలిక అభ్యర్థనలు షెడ్యూలింగ్ షార్డ్‌ల ద్వారా మైక్రో-బ్యాచ్‌లుగా ఫ్యూజ్ అయి పంపబడతాయి; ప్రత్యుత్తరాలు Leader-Follower రీడింగ్ కొరుటీన్‌లలో క్రమబద్ధంగా సరైన స్థానాలకు చేరుతాయి
- ఔట్-ఆఫ్-బ్యాండ్ క్వెరీ రద్దీ మరియు పరిశీలనీయత: `Client` హ్యాండ్‌షేక్ దశలో `BackendKeyData`ను నమోదు చేస్తుంది; `cancel_query()` ద్వారా `CancelRequest` పంపి సర్వర్‌పై నెమ్మదిగా నడిచే క్వెరీలను రద్దు చేయవచ్చు. `cancel_on_timeout` టైమర్ రద్దీ మరియు SQL సమయాన్ని నమోదు చేసే `on_query` హుక్‌లకు మద్దతు ఉంది
- `COPY` స్ట్రీమింగ్ ఇమ్‌పోర్ట్/ఎక్స్‌పోర్ట్: ప్రత్యేక ఛానెల్ ద్వారా సింక్రనస్ మద్దతుతో `copy_in` బల్క్ రైట్‌లు మరియు `copy_out` ఫ్రేమ్-వైజ్ కాల్‌బ్యాక్ అవుట్‌పుట్‌లు అందుబాటులో ఉంటాయి; పరిమిత కనెక్షన్ పూల్ `Pool` ద్వారా సమకాలిక ట్రాన్జాక్షన్‌లను వేరుచేస్తుంది
- `@lru.Lru` ప్రీకంపైల్డ్ స్టేట్‌మెంట్ క్యాష్, బైనరీ ఫలిత కాలమ్ డీకోడింగ్ మరియు సింగిల్-రౌండ్‌ట్రిప్ డ్యూప్-రిమూవల్: ఒకే ఆకారం గల SQLలను పారామీటర్ OID ఆధారంగా షార్డ్ చేసి ప్రీకంపైల్డ్ హ్యాండిల్‌లు క్యాష్ చేస్తుంది; తొలిసారి టేబుల్ సృష్టించి క్యాష్‌లోకి చేర్చినప్పుడు `@pg_proto.supports_binary_result` ఆధారంగా `result_formats`ను ముందుగా లెక్కిస్తుంది. క్యాష్ హిట్ సమయంలో, స్థానిక బైనరీ డీకోడింగ్ సామర్థ్యం గల కాలమ్‌లకు బైనరీ ఫలిత ఫార్మాట్‌ను అభ్యర్థిస్తుంది; కస్టమ్ `type_map` లేదా తేదీ-సమయ కాలమ్‌లకు టెక్స్ట్ ఫార్మాట్‌ను కొనసాగిస్తుంది. సమకాలిక కోల్డ్-స్టార్ట్‌లో ఒకే SQL అభ్యర్థించినప్పుడు `@rt.Waiter` ద్వారా ప్రీకంపైల్డ్ అభ్యర్థనలను ఫ్యూజ్ చేస్తుంది; క్యాష్ ఎవిక్షన్ సమయంలో `Close(S)` సందేశాలను కొత్త స్టేట్‌మెంట్‌ల సింగిల్-రౌండ్‌ట్రిప్‌లో ఫ్యూజ్ చేస్తుంది
- ట్రాన్జాక్షన్ స్థితి రక్షణ: `with_tx` బయట ఖాళీ `BEGIN`, `COMMIT`, `ROLLBACK` పంపడాన్ని నిరోధిస్తుంది; `with_tx` లోపల అపవాదం సంభవించినప్పుడు లేదా బాహ్య `@rt.race` రద్దీ సంభవించినప్పుడు, రద్దు చేయలేని ప్రాంతంలో `ROLLBACK`ను తిరిగి పంపుతుంది

## ఇంటర్‌ఫేస్ వివరణ

### కాన్ఫిగరేషన్ మరియు సింగిల్-నోడ్ క్లయింట్

- `Config::from_url(url)`: `postgres://` / `postgresql://` కనెక్షన్ స్ట్రింగ్‌లను పార్స్ చేస్తుంది; `sslmode` (`prefer` / `allow` ద్వారా `tls_optional` సెట్ చేసి, సర్వర్ TLSను తిరస్కరించినప్పుడు ప్లెయిన్‌టెక్స్ట్‌కు వెనక్కి మారుతుంది; `require` / `verify-*` ద్వారా TLS తప్పనిసరి చేస్తుంది), `sslrootcert`, `sslnegotiation=direct`, `application_name`, `connect_timeout` మరియు `auto_pipeline`లకు మద్దతు ఇస్తుంది. `Config` అదనంగా `cancel_on_timeout`, `on_query`, `query_timeout_ms`, `stmt_cache_capacity` మరియు `dialer` కాన్ఫిగరేషన్‌లకు మద్దతు ఇస్తుంది
- `Client`: `connect(conf)`, `connect_with(tr, conf)`, `with_client(conf, f)`, `query`, `query_one`, `query_scalar`, `exec`, `simple_query`, `with_tx`, `ping()`, `copy_in`, `copy_out`, `backend_key`, `cancel_query`, `auto_pipeline_enabled`, `flush_count`, `is_idle()`, `is_closed()`, `in_transaction()`, `transaction_status()`, `server_parameter(name)`, `next_notification()`, `try_next_notification()`, `take_notices()`, `set_type_decoder`, `close()`, `close_graceful()`
- `Notification`: అసింక్రనస్ నోటిఫికేషన్ స్ట్రక్చర్; `pid`, `channel`, `payload`లను కలిగి ఉంటుంది
- `Pool` / `PoolConfig` / `with_pool(conf, f)`: సెమాఫోర్ ఆధారిత పరిమిత అసింక్రనస్ కనెక్షన్ పూల్; `with_conn`, `with_tx`, `idle_count()`, `total_count()`, `is_closed()`, `close()`లకు మద్దతు ఇస్తుంది మరియు `Executor`ను అమలు చేస్తుంది
- `Executor`, `Tx`, `QueryResult`, `Row`: `Executor` అమలుదారు `query` మరియు `simple_query` మాత్రమే అందిస్తే సరిపోతుంది, `query_one` మరియు `exec` అనేవి `query` ఆధారంగా డీఫాల్ట్ అమలులను అందిస్తాయి

### అధిక అందుబాటు గల సమమిత క్లయింట్‌లు మరియు తప్పు రకాలు

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`: `node : Config` ద్వారా ఏక-నోడ్ కాన్ఫిగరేషన్ టెంప్లేట్‌ను పునఃఉపయోగించి, సమమిత నోడ్‌ల సమితి, వాయిదా మరియు హెడ్జింగ్ పరామితులతో కలిపి [peer](https://github.com/anydb-run/api/tree/main/peer) ద్వారా షెడ్యూల్ చేస్తుంది
- `PeerClient`: `connect(conf)`, `with_peer(conf, f)`, `read_only()`, `exec`, `query`, `query_one`, `query_scalar`, `simple_query`, `with_tx`, `ping()`, `active_peer()`, `is_closed()`, `reconnect()`, `close()`
- `ReadOnly`: రీడ్-ఓన్లీ రూటింగ్ కోసం `Executor` అమలును అందించి `query_scalar`ను సమకూర్చుతుంది, ఇది రిపాజిటరీ లాజిక్‌కు సమమిత స్లేవ్ నోడ్‌లు లేదా అదే ప్రధాన ఇన్‌స్టాన్స్‌ల మధ్య మారడానికి వీలు కల్పిస్తుంది
- `PgError`: `Transport(String)`, `Protocol(String)`, `Auth(String)`, `Server(@pg_proto.ServerError)`, `Decode(String)`, `Timeout`, `Closed`; `is_transport()` మరియు `message()` పద్ధతులను అందిస్తుంది

అడుగుస్థాయి ప్రోటోకాల్ ఎన్‌కోడింగ్/డీకోడింగ్ వివరాలు [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto)లో ఉన్నాయి.

## స్థానిక కంటైనర్ పరీక్షలు

డైరెక్టరీలో రెండు నోడ్‌ల PostgreSQL SCRAM-SHA-256 పరీక్షా వాతావరణం ఉంది; [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml) చూడండి. `ANYDB_LIVE_DOCKER=1` అని సెట్ చేసి `moon test --target native pg` నడిపితే, నిజమైన డేటాబేస్ ఎండ్-టు-ఎండ్ ఇంటిగ్రేషన్ పరీక్షలు నిర్వహించవచ్చు.
