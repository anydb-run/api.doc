# http/bench

HTTP प्रोटोकलका आधारभूत घटक, मिडलवेयर पाइपलाइन र HTTP/1.1 पाइपलाइनिङ सेवाका लागि माइक्रोबेन्चमार्क सुट; अनुरोध हेडर पार्सिङ, राउट वितरण र मेमोरी पाइप कनेक्सन प्रशोधनमा लाग्ने समय मापन गर्दछ।

[http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) र [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) लाई समेट्छ; वास्तविक लूपब्याक TCP तुलना [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp) मा हेर्नुहोस्।

## चलाउने तरिका

Native वा Wasm-GC मा मेमोरी-स्तरीय HTTP माइक्रोबेन्चमार्क चलाउनुहोस्:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Native, Wasm-GC माइक्रोबेन्चमार्क र लूपब्याक TCP तुलनात्मक परीक्षण एकै क्लिकमा चलाउनुहोस्:

```bash
bun ./http/bench/script/run.js
```

## मूल्याङ्कन आइटमहरू

- `headers_get_set_64`: `Headers` का केस-इन्सेन्सिटिभ खोज, सेट र डिलिट सञ्चालन
- `cookie_get_multi_64`: `@base.cookie_get` ले बहु-कुञ्जी-मानयुक्त `Cookie` अनुरोध हेडरबाट निर्दिष्ट फिल्ड निकाल्ने गर्छ
- `router_mw_put_16`: `Cors`, `RealIp` र `TraceLog` मिडलवेयर स्ट्याक हुँदै `Router` को `PUT` राउट वितरण
- `h1_pipe_get_20` / `h1_pipe_put_10`: `@h1.serve_conn` ले मेमोरी पाइपमा HTTP/1.1 पाइपलाइनिङ गरिएका `GET` र `PUT` अनुरोध प्रशोधन
