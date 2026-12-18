# demo/cf

[hix/core](https://github.com/anydb-run/api/tree/main/hix/core) वर आधारित, Cloudflare Workers Wasm-GC वर चालणारे बाइनरी RPC आणि कॅप्चा इंटरफेसचे बॅकएंड उदाहरण, तसेच `cloudflare:sockets` वापरून PostgreSQL आणि Valkey नोड्स शोधते (स्थिर फाइल्स होस्ट करत नाही).

डायनॅमिक विनंत्या JSPI नसलेल्या कॉलबॅक ब्रिजद्वारे MoonBit कोरुटीनमध्ये प्रवेश करतात, ज्यामुळे मूळ प्रवेशबिंदूसारखाच व्यवसाय रूटिंग आणि बहु-नोड फॉल्ट-ओव्हर साध्य होते.

फ्रंटएंड जोडपणे तपासणीसाठी (उदा. `Captcha.hix`), `~/rs/any/webc` मध्ये `bun dev` चालवा आणि डीफॉल्टनुसार `18762` पोर्टवर लिसन करणाऱ्या `bun demo/cf/dev.js` सोबत वापरा.

## संरचना आणि पुनर्वापर

- बहु-लक्ष्य प्रोब अनुकूलन लायब्ररी [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): `PG_URL` आणि `VK_URL` विश्लेषण तसेच बहु-नोड निरीक्षण लॉजिक एन्कॅप्युलेट करून, हे उदाहरण आणि [demo/native](https://github.com/anydb-run/api/tree/main/demo/native) या दोन्हींद्वारे संयुक्तपणे वापरले जाते.
- प्रवेशबिंदू ग्लू [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): मॉड्यूल प्रारंभ होताना `@cf_sock.init_cf_sockets()`, `@demo_db.register()` आणि रूटिंग फॅक्टरी नोंदवते, तसेच होस्टला `cf_on` आणि `http_start` एक्सपोर्ट करते.
- सॉकेट ब्रिज प्रवेशबिंदू [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): शुद्ध HTTP ब्रिजवर `cloudflare:sockets` माउंट करते, आणि [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) विनंत्या थेट ब्रिज स्तराकडे पुन्हा-प्रसारित करते
- सार्वजनिक स्क्रिप्ट आणि चाचणी सहाय्य: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) बाइनरी फ्रेम एन्कोडिंग-डिकोडिंग आणि फंक्शन ओळख विश्लेषण सांभाळते; [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) `workerd` रन डायरेक्टरी तयार करते; [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) स्थानिक अनुकरण सेवा प्रदान करते.

## कार्यक्षमता आणि आकार अनुकूलन

- अंतर्निहित SIMD128 निर्देश: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) `wasm` आणि `wasm-gc` लक्ष्यांसाठी [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) सक्रिय करते आणि `@simd` व्हेक्टर निर्देशांच्या मदतीने बफर बाइट्सची शोधप्रक्रिया वेगवान करते.
- एकसमान अनुकूलन पूर्वनिर्धारित: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) आणि [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) Cloudflare Workers द्वारे समर्थित वैशिष्ट्यांचा संच राखतात; [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) आणि [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js) यांद्वारे ते डीफॉल्टने सक्रिय केले जातात.
- रिलीज कटिंग आणि डीबगिंग संतुलन: Release बिल्डमध्ये `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` आणि `--strip-*` सक्रिय करून डीबगिंग विभाग काढून टाकले जातात; Debug बिल्डमध्ये `-O1 -g` वापरून डीबगिंग प्रतीके राखल्या जातात, तसेच स्क्रिप्ट `--opt` द्वारे अनुकूलन पातळी ओव्हरराइड करण्याची सुविधा देते.
- लिंक टाइम स्ट्रिंग ऑप्टिमायझेशन: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) मध्ये `use-js-builtin-string` आणि `imported-string-constants` सक्षम करा, `wasm_esm_integration_builtins` सह स्ट्रिंग ब्रिजचा आकार कमी करा

## कॉन्फिगरेशन स्पष्टीकरण

- लक्ष्य Worker चे नाव: स्थानिक `demo/cf/conf/cf/CF.js` मधून `CF_NAME` एक्सपोर्ट करा, किंवा पर्यावरण चल `CF_WORKER_NAME` वापरून ते ओव्हरराइट करा; कॉन्फिगर नसल्यास [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js) वर परत जाईल
- इंटरफेस प्रमाणीकरण: `~/.config/token/cf.js` मधून `CF_TOKEN` आणि `CF_ID` एक्सपोर्ट करा
- डेटाबेस आणि कॅश शोध: `demo/cf/conf/cf/env.js` मध्ये किंवा पर्यावरण चलांमध्ये `PG_URL`, `VK_URL` सेट करा; अनेक समकक्ष नोड्स इंग्रजी कॉमाने वेगळे करा; [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) हे `secret_text` म्हणून ओळखून अपलोड व बाँडिंग करेल

```sh
# अनेक नोड्ससाठी कनेक्शन स्ट्रिंगचे उदाहरण
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## चालवणे व तैनातीकरण

```sh
# demo/native आणि demo/cf दोन्हींचे एंड-टू-एंड चाचणी चालवा (SIMD128, RPC, कॅप्चा आणि फॉल्ट-ओव्हर तपासा)
bun test ./demo/test.js

# स्थानिक workerd विकास सेवा सुरू करा (डीफॉल्टनुसार http://127.0.0.1:18762 वर लिसन करते)
bun demo/cf/dev.js

# अनुक्रमे Debug व Release ऑप्टिमायझेशन स्तरावर बिल्ड तयार करा
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# ऑप्टिमायझ केलेले पॅकेज Cloudflare Workers वर अपलोड करून ऑनलाइन पडताळा चालवा
bun demo/cf/dist.js
```
