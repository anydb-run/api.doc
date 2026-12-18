# peer

धेरै समान-स्तरीय पक्षका लागि समर्पित सामान्य उच्च-उपलब्धता कनेक्सन व्यवस्थापन लाइब्रेरी, जसले लोड-ब्यालेन्सिङ रणनीति छनोट, घातांकीय पश्चात्-प्रतीक्षा–कूलडाउन–सर्किट-ब्रेकर, एकल-उडान पुनःकनेक्सन–संयोजन, अन्तर्विपरीत हेजिङमा कनेक्सन स्थापना तथा पावर-समान सुरक्षित फेलओभर प्रदान गर्छ।

धेरै समान-स्तरीय PostgreSQL, Valkey वा कुनै पनि अवस्था-रहित सर्भर नोड भएका परिदृश्यका लागि उपयुक्त; कनेक्सन व्यवस्थापनलाई पढाइ–लेखाइ सुरक्षा रणनीतिबाट अलग गर्छ: कल गर्ने पक्षले स्पष्ट रूपमा अपरेसनलाई पावर-समान (`retry=true`) जनाएको र विफलताको कारण ट्रान्सपोर्ट तहको विच्छेदन भएको अवस्थामा मात्र पुनःकनेक्सन र पुनःप्रयास गरिन्छ, जसले लेखन निर्देशहरू चुपचाप पुनःनिष्पादन हुनबाट रोक्छ।

## प्रयोग उदाहरण

`moon.pkg` मा समावेश गर्नुहोस्:

```moonbit
import {
  "anydb/api/peer",
}
```

धेरै समान-स्तरीय पक्षहरूको सूची, सहज भारित राउन्ड-रोबिन रणनीति र अन्तर्विपरीत हेजिङ ढिलाइ कन्फिगर गर्नुहोस्:

```moonbit
// समान-स्तरीय पक्षको स्ट्रिङ विश्लेषण (स्पष्ट रूपमा पोर्ट निर्दिष्ट नगरिएकामा default_port प्रयोग गरिन्छ)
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

// केवल पढाइ-मात्र वा पावर-समान अपरेसनमा retry=true सक्रिय गर्नुहोस्, जसले विच्छेदनपछि अर्को समान-स्तरीय पक्षमा स्विच गरी पुनःप्रयास गर्न अनुमति दिन्छ
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## एल्गोरिदम र कार्यसम्पादन

- लोड-ब्यालेन्सिङ: `Order` ले समान भार र कूलडाउनमा नभएका नोडहरूका लागि क्रमबद्ध नगरी छिटो पथ प्रयोग गर्न सक्छ; `RoundRobin` ले सहज भारित राउन्ड-रोबिन र एकल-नोड स्थिर-समय छिटो पथ कार्यान्वयन गर्छ, तथा प्राथमिकता स्तरअनुसार उच्च-भार ट्राफिकलाई समान रूपमा वितरण गर्छ; `Random` ले शून्यबाहिरका भारहरूको सञ्चित मानमा आधारित नमुना चयन गर्छ
- एक्स्पोनेन्सियल ब्याकअफ कुलडाउन: निरन्तर असफल हुने पियरहरूलाई दोब्बर हुँदै बढ्ने कुलडाउन समयअनुसार टाढा राखिन्छ, माथिल्लो सीमा `max_cooldown_ms` ले नियन्त्रण गर्छ, पुनः जडान सफल भएपछि कुलडाउन गणना रिसेट गरिन्छ
- इन्टरलिभ्ड हेज कनेक्सन: जब `hedge_ms` धनात्मक हुन्छ, मुख्य डायलले हेज थ्रेसहोल्ड नाघ्दा पनि जडान नभएमा ब्याकअप नोडलाई अगावै सक्रिय गरी प्रतिस्पर्धात्मक जडान गराइन्छ, पहिले सफल हुनेले जडान लिन्छ र ढिलो शाखा रद्द गरिन्छ
- समवर्ती सिङ्गलफ्लाइट पुनःजडान: [singleflight](https://github.com/anydb-run/api/tree/main/singleflight) पुनः प्रयोग गरी, धेरै कोरुटिनहरूले एकैसाथ विच्छेद पुनःजडान ट्रिगर गर्दा स्वचालित रूपमा एउटै जडानमा मिलाइन्छ

## इन्टरफेस विवरण

### नोड पार्सिङ र छनोट रणनीति

- `Peer(host, port, weight?, priority?)`, `Peer::parse(raw, default_port~, weight?, priority?)`, `Peer::parse_many(raws, default_port~, weight?, priority?)`: पियर नोडहरू परिभाषित र ब्याच पार्स गर्ने, IPv4, डोमेन नाम र `[IPv6]:port` ढाँचालाई समर्थन गर्छ
- `Balance`: `Order`, `Random`, `RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`: `select()`, `at(idx)` / `get(idx)`, `length()`, `mark_fail(idx)`, `mark_ok(idx)`

### हेज कनेक्सन र जडान व्यवस्थापक

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`: पियर सेट र ब्याकअफ, हेज कन्फिगरेसन
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`: `PeerSet` को छनोट अनुक्रमअनुसार क्रमिक वा हेज समवर्ती डायल सुरु गर्छ
- `PeerManager[C]`: `connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`, `acquire()`, `run_with_retry(retry~, is_transport_err, f)`, `reconnect()`, `active_peer()`, `is_closed()`, `close()`
- `PeerError`: `InvalidPeerConfig(String)`, `NoAvailablePeer(String)`, `PeerClosed`, `message()` विधि प्रदान गर्छ

## स्थानीय कन्टेनर परीक्षण

डाइरेक्टरीभित्रको कन्टेनर कन्फिगरेसन प्रयोग गरी नोड डाउन र वास्तविक समयमा स्विच हुने अवस्था सिमुलेट गर्न सकिन्छ, हेर्नुहोस् [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml)।
