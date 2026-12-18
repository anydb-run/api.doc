# http/bench

HTTP प्रोटोकॉलच्या मूलभूत घटकांसाठी, मिडलवेअर पाइपलाइन आणि HTTP/1.1 पाइपलाइनिंग सेवांसाठी मायक्रो-बेन्चमार्क संच; विनंती हेडर विश्लेषण, रूटिंग वितरण आणि मेमरी पाइप कनेक्शन प्रक्रियेसाठी लागणारा वेळ मोजतो.

[http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) आणि [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) यांचा समावेश आहे; वास्तविक लूपबॅक TCP तुलनेसाठी [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp) पहा.

## चालवण्याची पद्धत

Native किंवा Wasm-GC खाली मेमरी-स्तरावरील HTTP मायक्रो-बेन्चमार्क चालवा:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

एका क्लिकमध्ये Native, Wasm-GC मायक्रो-बेन्चमार्क आणि लूपबॅक TCP तुलनात्मक चाचणी चालवा:

```bash
bun ./http/bench/script/run.js
```

## मूल्यमापन प्रकल्प

- `headers_get_set_64`: `Headers` मधील केस-इन्सेन्सिटिव्ह शोध, सेट आणि डिलीट ऑपरेशन्स
- `cookie_get_multi_64`: `@base.cookie_get` वरून अनेक की-व्हॅल्यू जोड्या असलेल्या `Cookie` विनंती हेडरमधून निर्दिष्ट फील्ड काढणे
- `router_mw_put_16`: `Cors`, `RealIp` आणि `TraceLog` मिडलवेअर स्टॅकमधून जाणाऱ्या `Router` चे `PUT` रूटिंग वितरण
- `h1_pipe_get_20` / `h1_pipe_put_10`: `@h1.serve_conn` द्वारे मेमरी पाइपवरील HTTP/1.1 पाइपलाइन केलेल्या `GET` आणि `PUT` विनंत्यांची प्रक्रिया
