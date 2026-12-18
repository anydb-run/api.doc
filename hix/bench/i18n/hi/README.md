# hix/bench

`hix` RPC फ्रेमवर्क के माइक्रो-बेंचमार्क और एंड-टू-एंड शेड्यूलिंग परफॉर्मेंस टेस्ट सुइट, जिसमें वायर प्रोटोकॉल एन्कोडिंग-डिकोडिंग, कुकी एन्कोडिंग और सर्वर-साइड कंकरेंट रिक्वेस्ट डिस्ट्रिब्यूशन शामिल हैं, साथ ही Rust के नेटिव `hix` रेफरेंस इम्प्लीमेंटेशन से तुलना भी की गई है।

मुख्य कंपोनेंट्स [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) और [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) में देखे जा सकते हैं।

## चलाने का तरीका

Native या Wasm-GC के तहत रिलीज़ बेंचमार्क चलाएँ:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Native, Wasm-GC और Rust कंट्रोल ग्रुप के सभी बेंचमार्क चलाकर सारांश आउटपुट करें:

```bash
bun ./hix/bench/script/run.js
```

## मूल्यांकन प्रोजेक्ट्स

- `frame_encode_16` / `frame_encode_into_16`: बैच रिस्पॉन्स फ्रेम की इंडिपेंडेंट एन्कोडिंग और बफर रीयूज़ एन्कोडिंग
- `frame_decode_16` / `frame_decode_view_16`: बैच रिस्पॉन्स फ्रेम की पूर्ण डिकोडिंग और ज़ीरो-कॉपी व्यू ट्रैवर्सल
- `call_li_roundtrip_8`: `CallLi` बैच रिक्वेस्ट के `icode` एन्कोडिंग-डिकोडिंग और पैरामीटर वैलिडेशन का राउंडट्रिप
- `b64url_roundtrip_64`: डिवाइस कुकी के base64url एन्कोडिंग-डिकोडिंग थ्रूपुट
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`: सिंगल यूनरी कॉल, कंकरेंट बैच कॉल और सर्वर-साइड स्ट्रीमिंग पुश का एंड-टू-एंड शेड्यूलिंग
- `cookie_i_existing`: `CookieI` मिडलवेयर को माउंट करके वैध डिवाइस कुकी के साथ पूर्ण RPC लिंक का समय
