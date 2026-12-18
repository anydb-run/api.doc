# demo/cf

[hix/core](https://github.com/anydb-run/api/tree/main/hix/core) پر مبنی Cloudflare Workers Wasm-GC پر بائنری RPC اور کیپچا انٹرفیس کی بیک ایند مثال، جس میں `cloudflare:sockets` کے ذریعے PostgreSQL اور Valkey نوڈز کی پروبرا کی جاتی ہے (اسٹیٹک فائل ہوسٹنگ نہیں)۔

ڈائنامک درخواستیں نان JSPI کیوبیک بریجز کے ذریعے MoonBit کوروتین میں داخل ہوتی ہیں، جس سے نیٹو ایంటری کے ہم آہنگ بزنس راؤٹنگ اور ملٹی نوڈ فیولور سوئچنگ ممکن ہوتی ہے۔

فرانت اینڈ اینٹی گریٹن (جیسے `Captcha.hix`) کے لیے `~/rs/any/webc` میں `bun dev` چلائیں، اور اسے `bun demo/cf/dev.js` کے ساتھ استعمال کریں جو بطورِ پیشِ نظر `18762` پورٹ پر سنت کرتا ہے۔

## فن تعمیر اور دوبارہ استعمال

- کثیر اہدافی پروب ایڈاپٹیشن لائبریری [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): `PG_URL` اور `VK_URL` کی پارسنگ اور کثیر نوڈز کی جانچ کی منطق کو انکیپسولیٹ کرتی ہے، جسے یہ مثال اور [demo/native](https://github.com/anydb-run/api/tree/main/demo/native) دونوں مشترکہ طور پر کال کرتے ہیں
- انٹری گیلا [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): ماڈیول کی انیشیلائزیشن کے وقت `@cf_sock.init_cf_sockets()`، `@demo_db.register()` اور روٹنگ فیکٹری کو رجسٹر کرتا ہے، اور ہوسٹ کو `cf_on` اور `http_start` ایکسپورٹ کرتا ہے
- سوکیٹ بریجز انٹری پوائنٹ [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): محض HTTP بریجز کی بنیاد پر `cloudflare:sockets` منٹ کیا گیا ہے، [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) درخواستیں براہِ راست بریجز لیول پر فارورڈ کرتا ہے
- مشترکہ اسکرپٹس اور ٹیسٹنگ معاون ادوات: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) بائنری فریمز کی انکوڈنگ/ڈیکوڈنگ اور فنکشن شناخت کی پارسنگ سنبھالتا ہے، [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) `workerd` رن ڈائریکٹری تیار کرتا ہے، اور [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) مقامی سیمولیٹڈ سروس فراہم کرتا ہے

## کارکردگی اور حجم کی بہتری

- ان لائن SIMD128 ہدایات: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) `wasm` اور `wasm-gc` اہداف پر [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) فعال کرتا ہے، اور `@simd` ویکٹر ہدایات کے ذریعے بفر بائٹس کی بازیافت کو تیز کرتا ہے
- یکساں بہتری کی پیشگی ترتیبات: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) اور [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) Cloudflare Workers کے قابلِ سپورٹ فیچرز کے مجموعے کو برقرار رکھتے ہیں، اور [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) اور [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js) انہیں ڈیفالٹ طور پر فعال کرتے ہیں
- ریلیز کٹوتی اور ڈیبگنگ کا توازن: ریلیز بلڈ `--closed-world`، `--type-finalizing`، `--type-merging`، `--optimize-casts`، `--gufa-optimizing`، `-Oz` اور `--strip-*` فعال کرکے ڈیبگنگ سیکشنز ہٹاتا ہے؛ ڈیبگ بلڈ `-O1 -g` استعمال کرکے ڈیبگنگ سِمبلز برقرار رکھتا ہے، اور اسکرپٹ `--opt` کے ذریعے بہتری کی سطح اوور رائٹ کرنے کی سہولت دیتے ہیں
- لنک ٹائم اسٹرنگ بہتری: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) `use-js-builtin-string` اور `imported-string-constants` فعال کرتا ہے، اور `wasm_esm_integration_builtins` کے ہمراہ اسٹرنگ بریج کے حجم کو کم کرتا ہے

## کنفیگریشن کی وضاحت

- ہدفی Worker کا نام: مقامی `demo/cf/conf/cf/CF.js` میں `CF_NAME` ایکسپورٹ کریں، یا ماحولیاتی متغیر `CF_WORKER_NAME` کے ذریعے اسے اوور رائٹ کریں؛ کنفیگر نہ ہونے کی صورت میں [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js) پر واپسی ہوگی
- انٹرفیس کے شناختی معلومات: `~/.config/token/cf.js` میں `CF_TOKEN` اور `CF_ID` ایکسپورٹ کریں
- ڈیٹا بیس اور کیش کی جانچ: `demo/cf/conf/cf/env.js` میں یا ماحولیاتی متغیرات میں `PG_URL`، `VK_URL` سیٹ کریں، متعدد مساوی نوڈز کو انگریزی کوما سے الگ کریں، [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) انہیں `secret_text` کے طور پر شناخت کرکے اپ لوڈ بائنڈ کرے گا

```sh
# متعدد نوڈز کے کنیکشن اسٹرنگ کی مثال
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## چلانے اور تعیناتی

```sh
# demo/native اور demo/cf کو ڈھانپنے والا اینڈ ٹو اینڈ ٹیسٹ چلائیں (SIMD128، RPC، کیپچا اور فیولور سوئچنگ کی توثیق)
bun test ./demo/test.js

# مقامی workerd ڈویلپمنٹ سروس شروع کریں (بطورِ پیشِ نظر http://127.0.0.1:18762 پر سنت کرتی ہے)
bun demo/cf/dev.js

# Debug اور Release دونوں آپٹیمائزیشن لیولز پر الگ الگ کمپائل کریں
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# پیکیج اور آپٹیمائز کریں، Cloudflare Workers پر اپ لوڈ اور تعینات کریں، پھر آن لائن جانچ چلائیں
bun demo/cf/dist.js
```
