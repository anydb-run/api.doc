# http/bench/tcp

HTTP/1.1 लूपबैक TCP सर्वर थ्रूपुट तुलना बेंचमार्क; एक ही लोकल लूपबैक पर समवर्ती स्ट्रेस टेस्टिंग के तहत स्व-विकसित [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) तथा आधिकारिक `moonbitlang/core/async/http` सर्वर-साइड प्रदर्शन की तुलना।

मेमोरी-स्तरीय माइक्रो-बेंचमार्क के लिए [http/bench](https://github.com/anydb-run/api/tree/main/http/bench) देखें।

## चलाने का तरीका

यह बेंचमार्क केवल Native टारगेट का समर्थन करता है; इसे सीधे चलाया जा सकता है या थ्रूपुट तुलना का आउटपुट प्राप्त करने हेतु सारांश स्क्रिप्ट का उपयोग किया जा सकता है:

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## मूल्यांकन परियोजनाएँ

- `tcp_get_c1_300`: एक स्थायी कनेक्शन के माध्यम से लगातार `GET /health` अनुरोध
- `tcp_get_c16_1600`: समवर्ती स्थायी कनेक्शन के माध्यम से `GET /health` अनुरोध
- `tcp_put128_c16_1600`: समवर्ती स्थायी कनेक्शन के माध्यम से 128 बाइट पेलोड वाले `PUT /echo` इको-बैक अनुरोध
