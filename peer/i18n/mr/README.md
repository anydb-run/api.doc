# peer

बहु-पिअर एंडसाठीची सार्वत्रिक उच्च-उपलब्धता कनेक्शन व्यवस्थापन लायब्ररी, जी लोड बॅलन्सिंग धोरण निवड, एक्स्पोनेन्शियल बॅकऑफ-कूलडाउन सर्किट ब्रेकर, एकल-फ्लाइट रीकनेक्शन-एकत्रीकरण, इंटरलीव्ह्ड हेजिंगद्वारे कनेक्शन स्थापना आणि इडीपोटेंसी-सुरक्षित फेलओव्हर या सुविधा प्रदान करते.

अनेक पेअर PostgreSQL, Valkey किंवा कोणत्याही स्टेटलेस सर्व्हर-साइड नोड्स असलेल्या परिस्थितींसाठी उपयुक्त; कनेक्शन व्यवस्थापन आणि वाचन-लेखन सुरक्षा धोरणे यांचे वेगळेपण राखते: केवळ कॉलरने ऑपरेशन इडीपोटेंट असल्याचे स्पष्टपणे दर्शविले असल्यास (`retry=true`) आणि अपयशाचे कारण ट्रान्सपोर्ट स्तरावरील डिस्कनेक्शन असल्यासच रीकनेक्शन व पुनर्प्रयत्न केले जातात, ज्यामुळे लेखन कमांड्सचे गुप्तपणे पुन्हा चालवण्यापासून प्रतिबंध केला जातो.

## वापराचे उदाहरण

`moon.pkg` मध्ये आयात करा:

```moonbit
import {
  "anydb/api/peer",
}
```

बहु-पिअर एंडची यादी, स्मूथ-वेटेड राउंड-रॉबिन धोरण आणि इंटरलीव्ह्ड हेजिंग विलंब यांचे कॉन्फिगर करा:

```moonbit
// पेअ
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

// फक्त रीड-ओनली किंवा आयडेम्पोटंट ऑपरेशन्ससाठी retry=true सक्षम करा, जेणेकरून डिस्कनेक्ट झाल्यावर पुढील पीअरकडे स्विच करून पुन्हा प्रयत्न करता येईल
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## अल्गोरिदम आणि कामगिरी

- लोड बॅलन्सिंग: `Order` सर्व नोड्सचे वजन समान असून कोणताही नोड कूलडाउनमध्ये नसताना जलद मार्गावर क्रमवारी वगळण्यास समर्थन देते; `RoundRobin` स्मूथ वेटेड राउंड-रॉबिन आणि एकल नोडसाठी स्थिर-वेळ जलद मार्ग अंमलात आणते, तसेच प्राधान्य स्तरानुसार उच्च-वजनाचा ट्रॅफिक समान पणे वितरीत करते; `Random` शून्येतर वजनांच्या संचयी नमुनाकरणावर आधारित आहे
- घातांकीय बॅकऑफ कूलडाउन: सलग अपयशी ठरलेल्या पीअर्स टाळण्यासाठी त्यांचा कूलडाउन कालावधी दुप्पटीने वाढवला जातो; कमाल मर्यादा `max_cooldown_ms` द्वारे मर्यादित असते आणि पुन्हा कनेक्शन यशस्वी झाल्यावर कूलडाउन मोजणी रीसेट केली जाते
- स्टॅगर्ड हेज्ड कनेक्शन स्थापना: `hedge_ms` धन असताना, मुख्य डायल हेजिंग थ्रेशोल्डपेक्षा जास्त वेळ घेऊनही कनेक्शन स्थापित करू शकत नसल्यास स्पर्धात्मक कनेक्शन स्थापनेसाठी बॅकअप नोड्स आगाऊ सुरू केले जातात; सर्वात आधी यशस्वी होणारी शाखा कनेक्शन ताब्यात घेते आणि धीम्या शाखा रद्द केल्या जातात
- एकसमयी सिंगलफ्लाइट रीकनेक्शन: [singleflight](https://github.com/anydb-run/api/tree/main/singleflight) पुन्हा वापरले जाते; अनेक कोरूटिन एकाच वेळी डिस्कनेक्शननंतर रीकनेक्शन ट्रिगर करतात तेव्हा ते आपोआप एकाच कनेक्शन-स्थापना प्रयत्नात विलीन केले जातात

## इंटरफेस तपशील

### नोड पार्सिंग आणि निवड धोरणे

- `Peer(host, port, weight?, priority?)`、`Peer::parse(raw, default_port~, weight?, priority?)`、`Peer::parse_many(raws, default_port~, weight?, priority?)`: पीअर नोड्स परिभाषित करते आणि त्यांचे बॅच पार्सिंग करते, तसेच IPv4, डोमेन नावे आणि `[IPv6]:port` स्वरूपांना समर्थन देते
- `Balance`：`Order`、`Random`、`RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`：`select()`、`at(idx)` / `get(idx)`、`length()`、`mark_fail(idx)`、`mark_ok(idx)`

### हेज्ड कनेक्शन स्थापना आणि कनेक्शन व्यवस्थापक

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`: पीअर संच आणि बॅकऑफ व हेजिंग कॉन्फिगरेशन
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`: `PeerSet` निवड क्रमानुसार क्रमवार किंवा हेज्ड समांतर डायलिंग सुरू करते
- `PeerManager[C]`：`connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`、`acquire()`、`run_with_retry(retry~, is_transport_err, f)`、`reconnect()`、`active_peer()`、`is_closed()`、`close()`
- `PeerError`：`InvalidPeerConfig(String)`、`NoAvailablePeer(String)`、`PeerClosed`，`message()` पद्धत उपलब्ध करून देते

## स्थानिक कंटेनर चाचणी

नोड बंद पडणे आणि रिअल-टाइम स्विचओव्हर यांचे अनुकरण करण्यासाठी निर्देशिकेतील कंटेनर कॉन्फिगरेशन वापरता येते; [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml) पहा.
