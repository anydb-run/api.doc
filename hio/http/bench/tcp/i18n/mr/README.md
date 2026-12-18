# http/bench/tcp

HTTP/1.1 लूपबॅक TCP सर्व्हर थ्रूपुट तुलना बेंचमार्क; समान स्थानिक लूपबॅक समवर्ती दबाव-परीक्षेमध्ये स्वतः विकसित [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) आणि अधिकृत `moonbitlang/core/async/http` सर्व्हर कार्यक्षमतेची तुलना.

मेमरी-स्तरीय मायक्रो-बेंचमार्कसाठी [http/bench](https://github.com/anydb-run/api/tree/main/http/bench) पाहा.

## चालवण्याची पद्धत

हा बेंचमार्क फक्त Native टार्गेटसमर्थित आहे; तो थेट चालवता येतो किंवा सारांश स्क्रिप्टद्वारे थ्रूपुट तुलना आउटपुट मिळवता येते:

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## मूल्यमापन घटक

- `tcp_get_c1_300`: एका स्थायी कनेक्शनद्वारे सलग `GET /health` विनंत्या
- `tcp_get_c16_1600`: अनेक समवर्ती स्थायी कनेक्शनद्वारे `GET /health` विनंत्या
- `tcp_put128_c16_1600`: अनेक समवर्ती स्थायी कनेक्शनद्वारे 128 बाइट्स पेलोड असलेल्या `PUT /echo` इको विनंत्या पाठवणे
