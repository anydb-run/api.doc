# peer

మల్టీ-పీర్లకు ఉపయోగించే సాధారణ హై-అవailability కనెక్షన్ నిర్వహణ లైబ్రరీ, లోడ్ బ్యాలెన్సింగ్ స్ట్రాటజీ ఎంపిక, ఎక్స్పోనెన్షియల్ బ్యాక్-ఆఫ్ కోలింగ్ ఫ్యూజ్, సింగిల్-ఫ్లైట్ రీకనెక్షన్ మర్జింగ్, ఇంటర్లీవ్డ్ హెడ్జింగ్ కనెక్షన్ నిర్మాణం మరియు ఐడెంపటెంట్-సేఫ్ ఫెయిల్‌ఓవర్‌ను అందిస్తుంది.

వేరువేరు పీర్ PostgreSQL, Valkey లేదా ఏదైనా స్టేట్‌లెస్ సర్వర్-సైడ్ నోడ్లను కలిగిన పరిస్థితులకు తగినది, కనెక్షన్ నిర్వహణ మరియు రిడ్/రాన్ సేఫ్టీ పాలసీలను విడదీస్తుంది: కాలింగ్ పార్టీ పనిని ఐడెంపటెంట్‌గా (`retry=true`) సఫలుగా సూచించినప్పుడు మరియు వైఫల్యం కారణం ట్రాన్స్‌పోర్ట్ స్థాయి డిస్కనెక్ట్ అయినప్పుడు మాత్రమే రీకనెక్షన్ మరియు రీట్రైని అమలు చేస్తుంది, రాపిట్టల సైలెంట్ రీప్లే‌ను నివారిస్తుంది.

## ఉపయోగ ఉదాహరణ

`moon.pkg` లో import చేయండి:

```moonbit
import {
  "anydb/api/peer",
}
```

మల్టీ-పీర్ జాబితా, స్మూత్ వేయ్డ్ రౌండ్-రబిన్ స్ట్రాటజీ మరియు ఇంటర్లీవ్డ్ హెడ్జింగ్ డిలేని అమర్చండి:

```moonbit
// పీర్ స్ట్రింగ్‌ను పార్స్ చేయడం (explicitగా port సూచించకపోతే default_port ఉపయోగించబడుతుంది)
let p1 = @peer.Peer::parse("10.0.0.1:6379", default_port=6379, weight=2)
let p2 = @peer.Peer::parse("10.0.0.2", default_port=6379, weight=1)

let conf = @peer.PeerConfig(
  [p1, p2],
  balance=@peer.Balance::RoundRobin,
  hedge_ms=50,
)
let mgr = @peer.PeerManager::connect(
  conf,
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  peer => open_backend(peer),
)
defer mgr.close()

// read-only లేదా idempotent పనిలకు మాత్రమే retry=true పరారించండి, డిస్కనెక్ట్ తర్వాత తదుపరి పీరుకు మార్చి రీట్రై చేయడానికి అనుమతిస్తుంది
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## అల్గారిథమ్‌లు మరియు పర్ఫార్మెన్స్

- లోడ్ బ్యాలెన్సింగ్: `Order` సమాన వైతులు మరియు కోలింగ్ నోడ్లు లేనప్పుడు ఫాస్ట్ పాస్‌ ద్వారా సార్టింగ్‌ను తప్పించుకుంటుంది; `RoundRobin` స్మూత్ వేయ్డ్ రౌండ్-రబిన్ మరియు సింగిల్-నోడ్ కాంస్టెంట్ ఫాస్ట్ పాస్‌ను అమలు చేస్తుంది, ప్రాయారిటీ లెవెల్‌ల ప్రకారం హై వేయ్ట్ ట్రాఫిక్‌ను సమానంగా వ్యాపిస్తుంది; `Random` నిరీశ్మ వైతులను ఆధారంగా అక్యూమ్యులేటివ్ సాంప్లింగ్‌ని చేస్తుంది
- ఎక్స్పోనెన్షియల్ బ్యాక్-ఆఫ్ కోలింగ్: వరుసగా విఫలమైన పీర్లకు రెట్టింపయ్యే కోలింగ్ సమయంతో దూరంగా ఉంచుతుంది, పరిమితి `max_cooldown_ms` ద్వారా నియంత్రించబడుతుంది, రీకనెక్షన్ సఫలమైన తర్వాత కోలింగ్ కౌంట్ రీసెట్ అవుతుంది
- ఇంటర్లీవ్డ్ హెడ్జింగ్ కనెక్షన్ నిర్మాణం: `hedge_ms` ధనాత్మకం అయినప్పుడు, ప్రైమరీ డయాల్ హెడ్జింగ్ థ్రెషోల్డ్‌ను మించినప్పటికీ ఇంకా కనెక్షన్ నిర్మించలేకపోయినట్లయితే, స్పారక్ నోడ్‌ను ముందే ప్రారంభించి కనెక్షన్ పోటీని ప్రారంభిస్తుంది, ముందుగా సఫలమైనది కనెక్షన్‌ను అంగీకరించి మెడల బ్రాంచ్‌ను రద్దు చేస్తుంది
- కంకరెంట్ సింగిల్-ఫ్లైట్ రీకనెక్షన్: [singleflight](https://github.com/anydb-run/api/tree/main/singleflight) ను మళ్ళీ ఉపయోగిస్తుంది, బహుళ కోరూటిన్లు ఒకేసారి డిస్కనెక్ట్ రీకనెక్షన్‌ను ప్రేరేపించినప్పుడు అధికారికంగా ఒకే కనెక్షన్‌గా మర్జ్ అవుతాయి

## ఇంటర్‌ఫేస్ వివరణ

### నోడ్ పార్సింగ్ మరియు ఎంపిక వ్యూహం

- `Peer(host, port, weight?, priority?)`、`Peer::parse(raw, default_port~, weight?, priority?)`、`Peer::parse_many(raws, default_port~, weight?, priority?)`：పీర్ నోడ్‌లను నిర్వచించి, సమూహంగా పార్స్ చేస్తాయి; IPv4, డొమైన్ పేర్లు మరియు `[IPv6]:port` ఫార్మాట్‌లను మద్దతు ఇస్తాయి
- `Balance`：`Order`、`Random`、`RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`：`select()`、`at(idx)` / `get(idx)`、`length()`、`mark_fail(idx)`、`mark_ok(idx)`

### హెడ్జ్‌డ్ కనెక్షన్ ఏర్పాటు మరియు కనెక్షన్ మేనేజర్

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`：పీర్ సెట్, బ్యాక్‌ఆఫ్ మరియు హెడ్జింగ్ కాన్ఫిగరేషన్
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`：`PeerSet` ఎంపిక క్రమాన్ని అనుసరించి సీక్వెన్షియల్ లేదా హెడ్జ్‌డ్ సమకాలిక డయలింగ్‌ను ప్రారంభిస్తుంది
- `PeerManager[C]`：`connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`、`acquire()`、`run_with_retry(retry~, is_transport_err, f)`、`reconnect()`、`active_peer()`、`is_closed()`、`close()`
- `PeerError`：`InvalidPeerConfig(String)`、`NoAvailablePeer(String)`、`PeerClosed`，`message()` మెథడ్‌ను అందిస్తుంది

## స్థానిక కంటైనర్ పరీక్ష

నోడ్‌లు పడిపోవడాన్ని మరియు నిజ-సమయ మార్పును అనుకరించడానికి డైరెక్టరీలోని కంటైనర్ కాన్ఫిగరేషన్‌ను ఉపయోగించవచ్చు, [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml) చూడండి。
