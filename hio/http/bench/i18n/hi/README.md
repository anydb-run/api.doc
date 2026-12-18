# http/bench

HTTP प्रोटोकॉल के बुनियादी घटक, मिडलवेयर पाइपलाइन और HTTP/1.1 पाइपलाइनिंग सेवा का माइक्रो-बेंचमार्क सूट, जो अनुरोध हेडर पार्सिंग, रूटिंग वितरण और मेमोरी पाइप कनेक्शन प्रोसेसिंग की लागत मापता है।

[http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) और [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) शामिल हैं; वास्तविक लूपबैक TCP तुलना के लिए [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp) देखें।

## चलाने का तरीका

Native या Wasm-GC के तहत मेमोरी-स्तरीय HTTP माइक्रो-बेंचमार्क चलाएँ:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Native, Wasm-GC माइक्रो-बेंचमार्क और लूपबैक TCP तुलनात्मक परीक्षण को एक क्लिक में चलाएँ:

```bash
bun ./http/bench/script/run.js
```

## मूल्यांकन आइटम

- `headers_get_set_64`:`Headers` के केस-इनसेंसिटिव क्वेरी, सेट और डिलीट ऑपरेशन
- `cookie_get_multi_64`:`@base.cookie_get` से मल्टी-की-वैल्यू `Cookie` अनुरोध हेडर में से निर्दिष्ट फ़ील्ड का निष्कर्षण
- `router_mw_put_16`:`Router` का `Cors`, `RealIp` और `TraceLog` मिडलवेयर स्टैक के माध्यम से `PUT` रूटिंग वितरण
- `h1_pipe_get_20` / `h1_pipe_put_10`:`@h1.serve_conn` द्वारा मेमोरी पाइप पर HTTP/1.1 पाइपलाइनिंग `GET` और `PUT` अनुरोध प्रोसेसिंग
