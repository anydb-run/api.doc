# pg

पूर्णपणे MoonBit मध्ये कार्यान्वित असिंक्रोनस PostgreSQL क्लायंट; सामायिक पाइपलाइन आणि ट्रान्सपोर्ट लेयरच्या आधारे Native तसेच Cloudflare Workers `cloudflare:sockets` Wasm-GC लक्ष्यांना समर्थन.

SCRAM-SHA-256 / MD5 / प्लेन-टेक्स्ट प्रमाणीकरण, Direct TLS आणि StartTLS अपग्रेड, समकालिक पाइपलाइन विनंत्या, `with_tx` द्वारे एकाधिकारपूर्ण स्वयंचलित रोलबॅक ट्रान्झॅक्शन, `@lru.Lru` वर आधारित निश्चित-क्षमतेचा प्रीकंपाइल्ड स्टेटमेंट कॅश, एकाच राउंड-ट्रिपमध्ये कॅश-मिस झालेल्या प्रीकंपाइल्ड स्टेटमेंट्सचे विलीनीकरण, `LISTEN` / `NOTIFY` असिंक्रोनस नोटिफिकेशन चॅनेल, मर्यादित कनेक्शन पूल (`Pool`), तसेच अनेक पिअर्समधील फेलओव्हर आणि कनेक्शन-रीट्रायचे हेजिंग (`PeerClient` आणि `ReadOnly`) यांचे समर्थन.

## वापराचे उदाहरण

`moon.pkg` मध्ये आयात करा:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

कनेक्शन स्ट्रिंगद्वारे एकल PostgreSQL इंस्टन्सशी कनेक्ट करून समकालिक क्वेरी आणि ट्रान्झॅक्शन चालवा:

```moonbit
// URI वरून कॉन्फिगरेशन तयार करा आणि with_client द्वारे स्वयंचलितपणे बंद करण्याचे व्यवस्थापन करा
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // एकाच कनेक्शनमध्ये समकालिक पाइपलाइन पुनर्वापर आणि प्रीकंपाइल्ड कॅश हिट
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // एकाधिकारपूर्ण ट्रान्झॅक्शन: फंक्शनमध्ये त्रुटी आल्यास किंवा असिंक्रोनस रद्दीकरण झाल्यास protect_from_cancel द्वारे ROLLBACK पाठवा
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

अनेक पिअर PostgreSQL नोड्ससाठी उच्च-उपलब्धता रूटिंग आणि रीड-ओनली रीट्राय सक्रिय करा:

```moonbit
// कॉमा-विभाजित अनेक नोड्सच्या कनेक्शन स्ट्रिंगचे विश्लेषण आणि कनेक्शन-रीट्रायचे हेजिंग समर्थित
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // read_only() मध्ये Executor इंटरफेस व्यापलेले आहे; ट्रान्सपोर्ट तुटल्यास फेलओव्हर करून सुरक्षितपणे पुन्हा प्रयत्न करते
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // राइट क्वेरीचा कनेक्शन तुटल्यानंतर ती चुपचाप पुन्हा प्ले केली जात नाही
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## कार्यक्षमता-सुधारणाची रचना

- सामायिक [conn](https://github.com/anydb-run/api/tree/main/conn) `Pipeline` फुल-डुप्लेक्स मायक्रो-बॅच विलीनीकरण (`auto_pipeline` डीफॉल्टनुसार सक्रिय; `auto_pipeline` आणि `auto_pipeline_limit` वापरून ते समायोजित किंवा निष्क्रिय करता येते): एकाच कनेक्शनवरील समकालिक विनंत्या शेड्युलरद्वारे मायक्रो-बॅचमध्ये लिहून एकत्रित केल्या जातात; प्रतिसाद Leader-Follower रीडिंग कोरुटीनमध्ये क्रमानुसार योग्य स्थानी मांडले जातात
- आउट-ऑफ-बँड क्वेरी रद्दीकरण आणि ऑब्झर्व्हॅबिलिटी: `Client` हँडशेकदरम्यान `BackendKeyData` नोंदवतो; `cancel_query()` वापरून सर्व्हर्सवरील संथ क्वेरी रद्द करण्यासाठी `CancelRequest` पाठवता येते. `cancel_on_timeout` द्वारे वेळबद्ध रद्दीकरण आणि `on_query` हुकद्वारे SQL वेळ नोंदवणेही समर्थित आहे
- `COPY` स्ट्रीमिंग आयात-निर्यात: एकाधिकारपूर्ण चॅनेलद्वारे `copy_in` बल्क राइट आणि `copy_out` प्रत्येक-फ्रेम कॉलबॅक आउटपुटला समकालिक समर्थन देते; समकालिक ट्रान्झॅक्शन वेगळे ठेवण्यासाठी मर्यादित कनेक्शन पूल `Pool` वापरते
- `@lru.Lru` प्रीकंपाइल्ड स्टेटमेंट कॅश, बाइनरी रिझल्ट कॉलम डिकोडिंग आणि सिंगल-गो ड्युप्लिकेट-रिमूव्हल: समान आकाराच्या SQL साठी प्रीकंपाइल्ड स्टेटमेंट हँडल्स पॅरामीटर OID नुसार शार्ड करून कॅश केले जातात; पहिल्यांदा टेबल तयार करून कॅशमध्ये टाकताना `@pg_proto.supports_binary_result` नुसार `result_formats` पूर्वगणना केली जाते. कॅश-हिटदरम्यान नेटिव्ह बाइनरी डिकोडिंग क्षमता असलेल्या कॉलम्ससाठी बाइनरी रिझल्ट फॉर्मॅट विचारले जाते, तर कस्टम `type_map` किंवा दिनांक-वेळ कॉलम्ससाठी टेक्स्ट फॉर्मॅट राखले जाते. समकालिक कोल्ड-स्टार्टमध्ये समान SQL चालवताना `@rt.Waiter` वापरून प्रीकंपाइल्ड विनंत्या एकत्रित केल्या जातात; कॅशमधून एंट्री काढताना `Close(S)` संदेश नवीन स्टेटमेंटच्या एकाच राउंड-ट्रिपमध्ये विलीन केला जातो
- ट्रान्झॅक्शन स्थिती संरक्षण: `with_tx` च्या बाहेर स्वतंत्र `BEGIN`, `COMMIT`, `ROLLBACK` पाठवण्यापासून रोखते; `with_tx` च्या आत अपवाद उद्भवल्यास किंवा बाह्य `@rt.race` रद्दीकरण झाल्यास, नॉन-कॅन्सलेबल क्षेत्रात `ROLLBACK` परत पाठवते

## इंटरफेसचे स्पष्टीकरण

### कॉन्फिगरेशन आणि एकल-इंस्टन्स क्लायंट

- `Config::from_url(url)`: `postgres://` / `postgresql://` कनेक्शन स्ट्रिंग विश्लेषण; `sslmode` (`prefer` / `allow` हे `tls_optional` सेट करते आणि सर्व्हर्सने TLS नाकारल्यास प्लेन-टेक्स्टकडे माघार घेते; `require` / `verify-*` यांना TLS अनिवार्य), `sslrootcert`, `sslnegotiation=direct`, `application_name`, `connect_timeout` आणि `auto_pipeline` यांचे समर्थन. `Config` मध्ये `cancel_on_timeout`, `on_query`, `query_timeout_ms`, `stmt_cache_capacity` आणि `dialer`
- क्लायंट: `connect(conf)`, `connect_with(tr, conf)`, `with_client(conf, f)`, `query`, `query_one`, `query_scalar`, `exec`, `simple_query`, `with_tx`, `ping()`, `copy_in`, `copy_out`, `backend_key`, `cancel_query`, `auto_pipeline_enabled`, `flush_count`, `is_idle()`, `is_closed()`, `in_transaction()`, `transaction_status()`, `server_parameter(name)`, `next_notification()`, `try_next_notification()`, `take_notices()`, `set_type_decoder`, `close()`, `close_graceful()`
- `Notification`：असिंक्रोनस सूचना संरचना, ज्यात `pid`, `channel`, `payload` समाविष्ट आहेत
- `Pool` / `PoolConfig` / `with_pool(conf, f)`：सिग्नलवर आधारित मर्यादित असिंक्रोनस कनेक्शन पूल, जो `with_conn`, `with_tx`, `idle_count()`, `total_count()`, `is_closed()`, `close()` समर्थित करतो आणि `Executor` लागू करतो
- `Executor`, `Tx`, `QueryResult`, `Row`: `Executor` च्या अंमलबजावणीदारांनी केवळ `query` आणि `simple_query` उपलब्ध करून द्यावे; `query_one` आणि `exec` यांची डीफॉल्ट अंमलबजावणी `query` वर आधारित आहे

### उच्च उपलब्धतेसाठी सममित क्लायंट आणि त्रुटीचे प्रकार

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`: `node : Config` वापरून एकल-नोड कॉन्फिगरेशनचा पुनर्वापर करा; तसेच सममित नोड्सचा संच, माघार आणि हेजिंग पॅरामीटर यांच्यासह [peer](https://github.com/anydb-run/api/tree/main/peer) द्वारे समन्वय करा
- `PeerClient`: `connect(conf)`, `with_peer(conf, f)`, `read_only()`, `exec`, `query`, `query_one`, `query_scalar`, `simple_query`, `with_tx`, `ping()`, `active_peer()`, `is_closed()`, `reconnect()`, `close()`
- `ReadOnly`: केवळ-वाचनासाठीच्या रूटिंगसाठी `Executor` अंमलबजावणी करा आणि `query_scalar` उपलब्ध करून द्या; ज्याद्वारे रिपॉझिटरी लॉजिक सममित स्लेव्ह नोड किंवा त्याच प्राथमिक इन्स्टन्समध्ये स्विच करू शकते
- `PgError`: `Transport(String)`, `Protocol(String)`, `Auth(String)`, `Server(@pg_proto.ServerError)`, `Decode(String)`, `Timeout`, `Closed`; `is_transport()` आणि `message()` मेथड उपलब्ध आहेत

अंतर्निहित प्रोटोकॉलचे एन्कोडिंग आणि डिकोडिंग पाहा [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto).

## स्थानिक कंटेनर चाचणी

डायरेक्टरीमध्ये दोन-नोड PostgreSQL SCRAM-SHA-256 चाचणी वातावरण समाविष्ट आहे; पाहा [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml). `ANYDB_LIVE_DOCKER=1` सेट करून `moon test --target native pg` चालवल्यास वास्तविक डेटाबेसची एंड-टू-एंड एकत्रीकरण चाचणी पार पडते.
