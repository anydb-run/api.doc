# hix/bench

`hix` RPC फ्रेमवर्कचे मायक्रो-बेंचमार्क आणि एंड-टू-एंड शेड्युलिंग कार्यक्षमता चाचणीसंच; ज्यामध्ये वायर प्रोटोकॉल एन्कोडिंग-डिकोडिंग, Cookie एन्कोडिंग आणि सर्व्हरकडील समकालिक विनंती वितरण समाविष्ट असून, Rust मधील मूळ `hix` संदर्भ अंमलबजावणीशी तुलना केली आहे.

मुख्य घटक पाहण्यासाठी [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) आणि [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) वापरा.

## चालवण्याची पद्धत

Native किंवा Wasm-GC अंतर्गत release बेंचमार्क चालवा:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Native, Wasm-GC आणि Rust नियंत्रण गटांचे संपूर्ण बेंचमार्क चालवून सारांश निर्गमित करा:

```bash
bun ./hix/bench/script/run.js
```

## मूल्यमापन प्रकल्प

- `frame_encode_16` / `frame_encode_into_16`: बॅच प्रतिसाद फ्रेम्सचे स्वतंत्र एन्कोडिंग आणि बफर पुनर्वापर एन्कोडिंग
- `frame_decode_16` / `frame_decode_view_16`: बॅच प्रतिसाद फ्रेम्सचे संपूर्ण डिकोडिंग आणि शून्य-कॉपी व्ह्यू ट्रॅव्हर्सल
- `call_li_roundtrip_8`: `CallLi` बॅच विनंत्यांच्या `icode` कोडिंग-डिकोडिंग आणि पॅरामीटर सत्यापन राउंडट्रिप
- `b64url_roundtrip_64`: डिव्हाइस Cookie चे base64url कोडिंग-डिकोडिंग थ्रूपुट
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`: एकल युनरी कॉल, समकालिक बॅच कॉल आणि सर्व्हर-साइड स्ट्रीमिंग पुशचे एंड-टू-एंड शेड्युलिंग
- `cookie_i_existing`: `CookieI` मिडलवेअर माउंट करून वैध डिव्हाइस Cookie सह पूर्ण RPC लिंकचा विलंब
