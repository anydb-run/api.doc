# demo/cf

[hix/core](https://github.com/anydb-run/api/tree/main/hix/core) पर आधारित Cloudflare Workers Wasm-GC में बाइनरी RPC तथा कैप्चा इंटरफ़ेस चलाने का बैकएंड उदाहरण, `cloudflare:sockets` से PostgreSQL तथा Valkey नोड का पता लगाना (स्टैटिक फ़ाइल होस्टिंग नहीं)।

गतिशील अनुरोध गैर-JSPI कॉलबैक ब्रिजिंग के माध्यम से MoonBit कोरूटिन में प्रवेश करते हैं, जिससे नेटिव एंट्री से मेल खाती बिज़नेस राउटिंग तथा बहूनोड फेलओवर संभव होता है।

फ्रंटएंड जॉइंट डिबगिंग (जैसे `Captcha.hix`) हेतु `~/rs/any/webc` में `bun dev` चलाएँ, डिफ़ॉल्ट रूप से `18762` पोर्ट पर सुनते `bun demo/cf/dev.js` के साथ उपयोग करें।

## आर्किटेक्चर और पुन:प्रयोज्यता

- क्रॉस-टारगेट प्रोब एडैप्टेशन लाइब्रेरी [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): `PG_URL` व `VK_URL` के पार्सिंग तथा बहु-नोड पता-लगाने के लॉजिक को एनकैप्सुलेट करती है, जिसे यह उदाहरण व [demo/native](https://github.com/anydb-run/api/tree/main/demo/native) दोनों साझा रूप से कॉल करते हैं।
- प्रवेश-बिंदु ग्लू कोड [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): मॉड्यूल इनिशियलाइज़ेशन पर `@cf_sock.init_cf_sockets()`, `@demo_db.register()` व रूटिंग फ़ैक्टरी रजिस्टर करता है, साथ ही होस्ट को `cf_on` व `http_start` एक्सपोर्ट करता है।
- सॉकेट ब्रिजिंग एंट्री [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): शुद्ध HTTP ब्रिजिंग के आधार पर `cloudflare:sockets` का अडान, तथा [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) द्वारा अनुरोधों को सीधे ब्रिजिंग स्तर पर अग्रेषण
- सार्वजनिक स्क्रिप्ट व परीक्षण सहायता: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) बाइनरी फ़्रेम के एनकोडिंग-डिकोडिंग व फ़ंक्शन आइडेंटिफ़ायर पार्सिंग के लिए ज़िम्मेदार है, [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) `workerd` रनिंग डायरेक्टरी को असेंबल करता है, व [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) स्थानीय सिमुलेटेड सेवाएँ प्रदान करता है।

## प्रदर्शन व आकार अनुकूलन

- अंतर्निहित SIMD128 निर्देश: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) `wasm` व `wasm-gc` टारगेट पर [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) को सक्षम करता है, तथा `@simd` वेक्टर निर्देशों की मदद से बफ़र बाइट्स की खोज को तेज़ करता है।
- एकीकृत अनुकूलन प्रीसेट: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) व [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) Cloudflare Workers द्वारा समर्थित फ़ीचर सेट को बनाए रखते हैं, जिसे [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) व [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js) डिफ़ॉल्ट रूप से सक्षम करते हैं।
- रिलीज़ ट्रिमिंग व डीबगिंग संतुलन: Release बिल्ड `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` व `--strip-*` सक्षम करके डीबगिंग सेक्शन हटाता है; Debug बिल्ड `-O1 -g` से डीबगिंग सिंबल बनाए रखता है, व स्क्रिप्ट `--opt` के ज़रिए अनुकूलन स्तर को ओवरराइड करने की अनुमति देती है।
- लिंक-टाइम स्ट्रिंग अनुकूलन: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) `use-js-builtin-string` व `imported-string-constants` को सक्षम करता है, जो `wasm_esm_integration_builtins` के साथ मिलकर स्ट्रिंग ब्रिज का आकार कम करता है।

## कॉन्फ़िगरेशन विवरण

- टारगेट Worker का नाम: स्थानीय `demo/cf/conf/cf/CF.js` में `CF_NAME` एक्सपोर्ट करें, या एनवायरनमेंट वेरिएबल `CF_WORKER_NAME` से ओवरराइड करें; कॉन्फ़िगर न होने पर [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js) पर वापस चला जाता है।
- इंटरफ़ेस क्रेडेंशियल: `~/.config/token/cf.js` में `CF_TOKEN` व `CF_ID` एक्सपोर्ट करें।
- डेटाबेस और कैश जाँच: `demo/cf/conf/cf/env.js` में या पर्यावरण चर में `PG_URL`, `VK_URL` सेट करें, कई पीयर नोड्स को अंग्रेज़ी कॉमा से अलग करें, [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) इसे `secret_text` के रूप में पहचानकर अपलोड और बाइंड करेगा

```sh
# मल्टी-नोड कनेक्शन स्ट्रिंग का उदाहरण
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## रनिंग और डिप्लॉयमेंट

```sh
# demo/native तथा demo/cf को शामिल करने वाले एंड-टू-एंड टेस्ट चलाएँ (SIMD128, RPC, कैप्चा तथा फेलओवर की सत्यापन)
bun test ./demo/test.js

# स्थानीय workerd डेवलपमेंट सर्विस शुरू करें (डिफ़ॉल्ट: http://127.0.0.1:18762 पर सुनता है)
bun demo/cf/dev.js

# Debug और Release ऑप्टिमाइज़ेशन स्तरों के अनुसार अलग-अलग बिल्ड आर्टिफ़ैक्ट कंपाइल करें
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# पैकेजिंग ऑप्टिमाइज़ेशन करें, Cloudflare Workers पर अपलोड और डिप्लॉय करें, फिर ऑनलाइन सत्यापन चलाएँ
bun demo/cf/dist.js
```
