# peer

बहु-पीयर सिस्टम के लिए एक सामान्य उच्च-उपलब्धता कनेक्शन प्रबंधन लाइब्रेरी, जो लोड-बैलेंसिंग रणनीति चयन, एक्सपोनेंशियल बैकऑफ़ कूलडाउन और सर्किट ब्रेकर, सिंगल-फ़्लाइट रीकनेक्शन मर्जिंग, इंटरलीव्ड हेजिंग कनेक्शन निर्माण, तथा आइडेम्पोटेंट-सुरक्षित फ़ेलओवर प्रदान करती है।

यह उन परिदृश्यों के लिए उपयुक्त है जिनमें कई पीयर PostgreSQL, Valkey या किसी भी स्टेटलेस सर्वर नोड हों; यह कनेक्शन प्रबंधन को पढ़ने-लिखने की सुरक्षा रणनीतियों से अलग करता है: केवल तभी रीकनेक्शन और रिट्राई किए जाते हैं जब कॉलर स्पष्ट रूप से ऑपरेशन को आइडेम्पोटेंट (`retry=true`) के रूप में चिह्नित करे और विफलता का कारण ट्रांसपोर्ट लेयर का डिस्कनेक्शन हो, ताकि लिखने वाले निर्देश चुपचाप दोबारा न चलाए जाएँ।

## उपयोग का उदाहरण

`moon.pkg` में इसे शामिल करें:

```moonbit
import {
  "anydb/api/peer",
}
```

बहु-पीयर सूची, स्मूथ वेटेड राउंड-रॉबिन रणनीति और इंटरलीव्ड हेजिंग विलंबता कॉन्फ़िगर करें:

```moonbit
// पीयर स्ट्रिंग पार्स करें (पोर्ट स्पष्ट रूप से निर्दिष्ट न होने पर default_port उपयोग होता है)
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

// केवल read-only या idempotent कार्यों के लिए retry=true सक्षम करें, जो कनेक्शन विच्छिन्न होने के बाद अगले पीयर पर स्विच करके पुनः प्रयास की अनुमति देता है
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## एल्गोरिदम और प्रदर्शन

- लोड बेलेंसिंग: `Order` समान वेट वाली और बिना कोलिंग नोड्स की स्थिति में फ़ास्ट-पाथ के माध्यम से सॉर्टिंग स्किप करने का समर्थन करती है; `RoundRobin` स्मूथ वेइटेड राउंड-रॉबिन और सिंगल-नोड कॉन्स्टेंट फ़ास्ट-पाथ लागू करती है, प्रायोरिटी लेवल के अनुसार उच्च-वेट ट्रैफ़िक को एकसमान रूप से फैलाती है; `Random` गैर-शून्य वेट पर आधारित क्युम्युलेटिव सैंपलिंग करती है
- एक्सपोनेंशियल बैकऑफ़ कोलिंग: लगातार विफल पीयर के लिए डबलिंग वृद्धि वाले कोलिंग टाइम द्वारा एवीडेंस, ऊपरी सीमा `max_cooldown_ms` से बंधी, रि-कनेक्ट सफल होने पर कोलिंग काउंटर रीसेट
- इंटरलीव्ड हेज्ड कनेक्शन: जब `hedge_ms` धनात्मक हो, तो प्रमुख डायल हेजिंग थ्रेशोल्ड पार कर चुके होने पर भी कनेक्शन न बनने पर बैकअप नोड को पहले से सक्रिय किया जाता है; जो पहले सफल हो वह कनेक्शन संभालता है और धीमे ब्रांच को रद्द कर देता है
- कॉन्करेट सिंगलफ्लाइट रि-कनेक्ट: [singleflight](https://github.com/anydb-run/api/tree/main/singleflight) का पुनर्भोग, जब कई कॉरूटिन्स एक साथ कनेक्शन विच्छिन्नता-रि-कनेक्ट ट्रिगर करते हैं तो वे स्वतः एक ही कनेक्शन एस्टेबलिशमेंट में मिलित हो जाते हैं

## इंटरफ़ेस विवरण

### नोड पार्सिंग और चयन रणनीति

- `Peer(host, port, weight?, priority?)`, `Peer::parse(raw, default_port~, weight?, priority?)`, `Peer::parse_many(raws, default_port~, weight?, priority?)`: पीयर नोड्स की परिभाषा और बल्क पार्सिंग, IPv4, डोमेन नेम और `[IPv6]:port` फ़ॉर्मेट का समर्थन
- `Balance`: `Order`, `Random`, `RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`: `select()`, `at(idx)` / `get(idx)`, `length()`, `mark_fail(idx)`, `mark_ok(idx)`

### हेज्ड कनेक्शन एस्टेबलिशमेंट और कनेक्शन मैनेजर

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`: पीयर सेट और बैकऑफ़, हेजिंग कॉन्फ़िग्यूरेशन
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`: `PeerSet` के चयन सीक्वेंस के अनुसार सीक्वेंशियल या हेज्ड कॉन्कुरेंट डायलिंग प्रारंभ
- `PeerManager[C]`: `connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`, `acquire()`, `run_with_retry(retry~, is_transport_err, f)`, `reconnect()`, `active_peer()`, `is_closed()`, `close()`
- `PeerError`: `InvalidPeerConfig(String)`, `NoAvailablePeer(String)`, `PeerClosed`, `message()` मेथड प्रदान करता है

## लोकल कंटेनर टेस्टिंग

डायरेक्टरी में उपलब्ध कंटेनर कॉन्फ़िग के उपयोग से नोड डाउन और रीयल-टाइम स्विचइंग का सिमुलेशन किया जा सकता है, देखें [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml)।
