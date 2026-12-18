# peer

બહુ-પીયર પરિદૃશ્યો માટેની સામાન્ય હાઈ-અવેલેબિલિટી કનેક્શન મેનેજમેન્ટ લાઇબ્રેરી, જે લોડ-બેલેન્સિંગ સ્ટ્રેટેજીની પસંદગી, એક્સપોનેન્શિયલ બેકઓફ કૂલડાઉન અને સર્કિટ-બ્રેકર, સિંગલ-ફ્લાઇટ રીકનેક્શનનું વિલય, ઇન્ટરલીવ્ડ હેજિંગ દ્વારા કનેક્શન સ્થાપન તથા આઇડેમ્પોટન્ટ અને સુરક્ષિત ફેઇલઓવર પૂરું પાડે છે.

આ અનેક પીયર PostgreSQL, Valkey અથવા કોઈપણ સ્ટેટલેસ સર્વર નોડ ધરાવતા પરિદૃશ્યો માટે યોગ્ય છે અને કનેક્શન મેનેજમેન્ટને વાંચન-લેખન સુરક્ષા નીતિઓથી અલગ રાખે છે: જ્યારે કોલર સ્પષ્ટપણે ઓપરેશનને આઇડેમ્પોટન્ટ તરીકે ચિહ્નિત કરે (`retry=true`) અને નિષ્ફળતાનું કારણ ટ્રાન્સપોર્ટ-લેયર ડિસ્કનેક્શન હોય ત્યારે જ રીકનેક્શન અને રીટ્રાય કરવામાં આવે છે, જેથી લેખન નિર્દેશોનું મૂકમૂકે પુનઃપ્લે થવાનું ટાળી શકાય.

## ઉપયોગનું ઉદાહરણ

`moon.pkg`માં આયાત કરો:

```moonbit
import {
  "anydb/api/peer",
}
```

બહુ-પીયર સૂચિ, સ્મૂથ વેઇટેડ રાઉન્ડ-રોબિન સ્ટ્રેટેજી અને ઇન્ટરલીવ્ડ હેજિંગ ડિલે કૉન્ફિગર કરો:

```moonbit
// પીયર સ્ટ્રિંગ્સને પાર્સ કરો (સ્પષ્ટપણે પોર્ટ નિર્દિષ્ટ ન હોય તો default_port વાપરો)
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

// માત્ર રીડ-ઓનલી અથવા આઇડેમ્પોટન્ટ ઓપરેશનો માટે retry=true સક્રિય કરો, જેથી ડિસ્કનેક્શન પછી આગામી પીયર પર રીટ્રાય કરી શકાય
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## અલ્ગોરિધમ અને પ્રદર્શન

- લોડ-બેલેન્સિંગ: `Order` સમાન વજન ધરાવતા અને કૂલડાઉનમાં ન હોય તેવા નોડ્સ માટે સોર્ટિંગ ટાળતો ફાસ્ટ પાથ ટેકે છે; `RoundRobin` સ્મૂથ વેઇટેડ રાઉન્ડ-રોબિન અને સિંગલ-નોડ કોન્સ્ટન્ટ-ટાઇમ ફાસ્ટ પાથ અમલમાં મૂકે છે, જે પ્રાથમિકતા સ્તર અનુસાર ઊંચા વજનવાળા ટ્રાફિકને સમાન રીતે વિતરિત કરે છે; `Random` શૂન્યેતર વજનના સંચિત મૂલ્ય પર આધારિત સેમ્પલિંગ કરે છે
- એક્સપોનેન્શિયલ બેકઓફ કૂલડાઉન: સતત નિષ્ફળ થતા પીયર્સ માટે બમણા થતા કૂલડાઉન સમય સાથે તેમને ટાળવામાં આવે છે; મર્યાદા `max_cooldown_ms` દ્વારા નક્કી થાય છે અને રીકનેક્શન સફળ થયા પછી કૂલડાઉન કાઉન્ટ રીસેટ થાય છે
- ઇન્ટરલીવ્ડ હેજિંગ દ્વારા કનેક્શન સ્થાપન: જ્યારે `hedge_ms` ધન હોય અને મુખ્ય ડાયલિંગ હેજિંગ થ્રેશોલ્ડ પાર કર્યા પછી પણ કનેક્શન સ્થાપિત ન થાય, ત્યારે બૅકઅપ નોડ્સને અગાઉથી કનેક્શન સ્થાપન માટે સ્પર્ધા કરવા માટે શરૂ કરવામાં આવે છે; પહેલાં સફળ થતો નોડ કનેક્શન સંભાળી લે છે અને ધીમો બ્રાન્ચ રદ કરી દે છે
- કન્કરન્ટ સિંગલ-ફ્લાઇટ રીકનેક્શન: [singleflight](https://github.com/anydb-run/api/tree/main/singleflight)નું પુનઃઉપયોગ કરે છે; જ્યારે અનેક કોરુટિન્સ એકસાથે ડિસ્કનેક્શન પછી રીકનેક્શન શરૂ કરે ત્યારે તેઓ સ્વચાલિત રીતે એક જ કનેક્શન સ્થાપનમાં વિલીન થાય છે

## ઇન્ટરફેસ વિવરણી

### નોડ પાર્સિંગ અને પસંદગીની સ્ટ્રેટેજી

- `Peer(host, port, weight?, priority?)`, `Peer::parse(raw, default_port~, weight?, priority?)`, `Peer::parse_many(raws, default_port~, weight?, priority?)`: પીયર નોડ્સને વ્યાખ્યાયિત અને સમૂહમાં પાર્સ કરે છે; IPv4, ડોમેન નામ અને `[IPv6]:port` ફોર્મેટને સપોર્ટ કરે છે
- `Balance`: `Order`, `Random`, `RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`: `select()`, `at(idx)` / `get(idx)`, `length()`, `mark_fail(idx)`, `mark_ok(idx)`

### હેજિંગ કનેક્શન સ્થાપન અને કનેક્શન મેનેજર

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`: પીયર્સનો સમૂહ તથા બેકઓફ અને હેજિંગ કૉન્ફિગરેશન
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`: `PeerSet` અનુસાર પસંદ કરેલા ક્રમમાં અથવા હેજિંગ સાથે કન્કરન્ટ ડાયલિંગ શરૂ કરે છે
- `PeerManager[C]`: `connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`, `acquire()`, `run_with_retry(retry~, is_transport_err, f)`, `reconnect()`, `active_peer()`, `is_closed()`, `close()`
- `PeerError`: `InvalidPeerConfig(String)`, `NoAvailablePeer(String)`, `PeerClosed`; `message()` મેથડ પૂરું પાડે છે

## સ્થાનિક કન્ટેનર પરીક્ષણ

નોડ્સના બંધ થવા અને રિયલ-ટાઇમ સ્વિચિંગનું અનુકરણ કરવા માટે ડિરેક્ટરીમાં રહેલા કન્ટેનર કૉન્ફિગરેશનનો ઉપયોગ કરી શકાય છે; જુઓ [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml).
