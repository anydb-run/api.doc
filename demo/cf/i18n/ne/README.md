# demo/cf

[hix/core](https://github.com/anydb-run/api/tree/main/hix/core) मा आधारित Cloudflare Workers Wasm-GC मा चल्ने बाइनरी RPC र क्याप्चा इन्टरफेसको ब्याकएन्ड उदाहरण, जसले `cloudflare:sockets` मार्फत PostgreSQL र Valkey नोडहरू पत्ता लगाउँछ (स्थिर फाइलहरू होस्ट गर्दैन)।

डाइनामिक अनुरोधहरू गैर-JSPI कलब्याक ब्रिज हुँदै MoonBit कोरुटिनमा प्रवेश गर्छन्, जसले नेटिभ इन्ट्रीसँग मेल खाने व्यावसायिक रुटिङ र मल्टि-नोड फेलओभर कार्यान्वयन गर्छ।

फ्रन्टएन्ड संयुक्त परीक्षण (जस्तै `Captcha.hix`) का लागि `~/rs/any/webc` मा `bun dev` चलाउनुहोस् र डिफल्ट रूपमा `18762` पोर्टमा सुनिरहने `bun demo/cf/dev.js` सँग प्रयोग गर्नुहोस्।

## आर्किटेक्चर र पुनःप्रयोग

- क्रस-टार्गेट प्रोब अनुकूलन लाइब्रेरी [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): `PG_URL` र `VK_URL` पार्सिङ र बहु-नोड पत्ता लगाउने लजिक एन्क्याप्सुलेट गर्छ, यो उदाहरण र [demo/native](https://github.com/anydb-run/api/tree/main/demo/native) दुवैले संयुक्त रूपमा कल गर्न सक्छन्
- इन्ट्री ग्लु [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): मोड्युल इनिसियलाइजेसनमा `@cf_sock.init_cf_sockets()`, `@demo_db.register()` र रुटिङ फ्याक्टरी रजिस्टर गर्छ, र होस्टमा `cf_on` र `http_start` एक्सपोर्ट गर्छ
- सकेट ब्रिज इन्ट्री [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): शुद्ध HTTP ब्रिजमा `cloudflare:sockets` जोड्छ, र [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) ले अनुरोधहरूलाई सिधै ब्रिज लेयरमा फरवार्ड गर्छ
- साझा स्क्रिप्ट र परीक्षण सहयोग: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) ले बाइनरी फ्रेम एन्कोडिङ–डिकोडिङ र फलन पहिचान विश्लेषणको जिम्मा सम्हाल्छ, [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) ले `workerd` सञ्चालन निर्देशक सङ्कलन गर्छ, [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) ले स्थानीय अनुकरण सेवा प्रदान गर्छ

## प्रदर्शन र आकार अनुकूलन

- इनलाइन SIMD128 निर्देश: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) ले `wasm` र `wasm-gc` लक्ष्यमा [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) सञ्चालन गरी `@simd` भेक्टर निर्देशको सहायताले बफर बाइट खोजीलाई तीव्र बनाउँछ
- एकीकृत अनुकूलन पूर्वनिर्धारण: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) र [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) ले Cloudflare Workers ले समर्थन गर्ने विशेषता सङ्ग्रह व्यवस्थापन गर्छन्, र [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) तथा [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js) ले तिनलाई डिफल्ट रूपमा सञ्चालन गर्छन्
- रिलिज कट–डाउन र डिबगिङ सन्तुलन: Release बिल्डले `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` र `--strip-*` सञ्चालन गरी डिबगिङ खण्ड हटाउँछ; Debug बिल्डले `-O1 -g` प्रयोग गरी डिबगिङ प्रतीकहरू कायम राख्छ, स्क्रिप्टले `--opt` मार्फत अनुकूलन स्तर ओभरराइट गर्न समर्थन गर्छ
- लिङ्क समय स्ट्रिङ्ग अनुकूलन: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) ले `use-js-builtin-string` र `imported-string-constants` सञ्चालन गरी `wasm_esm_integration_builtins` सँग मिल्दोजुल्दो गरेर स्ट्रिङ्ग ब्रिज आकार घटाउँछ

## सेटिङ विवरण

- लक्ष्य Worker नाम: स्थानीय `demo/cf/conf/cf/CF.js` मा `CF_NAME` निर्यात गर्नुहोस्, वा वातावरण चर `CF_WORKER_NAME` मार्फत ओभरराइट गर्नुहोस्; सेट गरिएको छैन भने [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js) मा फर्किन्छ
- इन्टरफेस प्रमाणीकरण क्रेडेन्सियल: `~/.config/token/cf.js` मा `CF_TOKEN` र `CF_ID` निर्यात गर्नुहोस्
- डेटाबेस र क्यास पत्ता लगाउने: `demo/cf/conf/cf/env.js` मा वा वातावरण चरमार्फत `PG_URL`, `VK_URL` सेट गर्नुहोस्; धेरै समकक्ष नोडहरूलाई अङ्ग्रेजी अल्पविरामले छुट्याउनुहोस्, [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) ले तिनलाई `secret_text` को रूपमा पहिचान गरी अपलोड र बाइन्ड गर्नेछ

```sh
# धेरै नोडहरूको कनेक्सन स्ट्रिङ उदाहरण
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## सञ्चालन र परिनियोजन

```sh
# demo/native र demo/cf दुवैलाई कभर गर्ने एन्ड-टु-एन्ड परीक्षण चलाउनुहोस् (SIMD128, RPC, क्याप्चा र फेलओभर जाँच गर्नुहोस्)
bun test ./demo/test.js

# स्थानीय workerd डेभलपमेन्ट सेवा सुरु गर्नुहोस् (डिफल्ट रूपमा http://127.0.0.1:18762 मा सुनिरहन्छ)
bun demo/cf/dev.js

# Debug र Release अनुकूलन स्तरहरूमा क्रमशः बिल्ड उत्पादनहरू कम्पाइल गर्नुहोस्
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# अनुकूलनका लागि प्याकेज गरी Cloudflare Workers मा अपलोड र परिनियोजन गरेर अनलाइन जाँच चलाउनुहोस्
bun demo/cf/dist.js
```
