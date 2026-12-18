# demo/cf

[hix/core](https://github.com/anydb-run/api/tree/main/hix/core)ৰ ওপৰত ভিত্তি কৰি Cloudflare Workers Wasm-GC-ত বাইনেৰী RPC আৰু কেপচা ইণ্টাৰফেচ চলাওঁৱা বেকএণ্ড উদাহৰণ, আৰু `cloudflare:sockets`-ৰ জৰিয়তে PostgreSQL আৰু Valkey ন'ড সনাক্ত কৰে (ষ্টেটিক ফাইল হ'ষ্ট নকৰে)।

ডাইনামিক অনুৰোধ JSPI-বহিৰ্ভূত কলবেক ব্ৰিজৰ জৰিয়তে MoonBit ক'ৰুটিনলৈ প্ৰৱেশ কৰে, নেটিভ এণ্ট্ৰিৰ সৈতে একে বিজনেছ ৰুটিং আৰু বহু-ন'ড ফেইলওভাৰ বাস্তৱায়িত হয়।

ফ্ৰণ্টএণ্ড যৌথ ডিবাগিংৰ বাবে (যেনে `Captcha.hix`), `~/rs/any/webc`-ত `bun dev` চলাওক, আৰু ডিফ'ল্টতে `18762` প'ৰ্টত শুনি থকা `bun demo/cf/dev.js`-ৰ সৈতে ব্যৱহাৰ কৰক।

## স্থাপত্য আৰু পুনঃব্যৱহাৰ

- ক্ৰছ-টাৰ্গেট প্ৰ’ব এডেপ্টেচন লাইব্ৰেৰী [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): `PG_URL` আৰু `VK_URL` পাৰ্সিং তথা বহু-ন’ড পৰীক্ষণ লজিকক এনকেপচুলেট কৰে; এই উদাহৰণ আৰু [demo/native](https://github.com/anydb-run/api/tree/main/demo/native)-এ ইয়াক যৌথভাৱে কল কৰে।
- এণ্ট্ৰি গ্লু [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): মডিউল ইনিচিয়েলাইজেচনৰ সময়ত `@cf_sock.init_cf_sockets()`, `@demo_db.register()` আৰু ৰাউটিং ফেক্টৰী ৰেজিষ্টাৰ কৰে, লগতে হোষ্টলৈ `cf_on` আৰু `http_start` এক্সপ’ৰ্ট কৰে।
- ছকেট ব্ৰিজ এণ্ট্ৰি [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): শুদ্ধ HTTP ব্ৰিজৰ ওপৰত `cloudflare:sockets` মাউণ্ট কৰে, [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js)-এ অনুৰোধসমূহ পোনপটীয়াকৈ ব্ৰিজ স্তৰলৈ ফৰৱাৰ্ড কৰে
- কমন স্ক্ৰিপ্ট আৰু টেষ্ট সহায়ক: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js)-এ বাইনেৰী ফ্ৰেম এনক’ডিং/ডিক’ডিং আৰু ফাংচন আইডেণ্টিফায়াৰ পাৰ্সিংৰ দায়িত্ব পালন কৰে; [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js)-এ `workerd` ৰান ডাইৰেক্টৰী গঠন কৰে; [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js)-এ ল’কেল ছিমুলেটেড ছাৰ্ভিচ প্ৰদান কৰে।

## কাৰ্যক্ষমতা আৰু ভলিউম অপ্টিমাইজেচন

- ইনলাইন SIMD128 নিৰ্দেশ: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg)-এ `wasm` আৰু `wasm-gc` টাৰ্গেটত [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) সক্ৰিয় কৰে আৰু `@simd` ভেক্টৰ নিৰ্দেশৰ সহায়ত বাফাৰ বাইট অনুসন্ধান ত্বৰান্বিত কৰে।
- একীকৃত অপ্টিমাইজেচন প্ৰিছেট: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) আৰু [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js)-এ Cloudflare Workers-এ সমৰ্থন কৰা ফিচাৰসমূহৰ ছেট মেইন্টেইন কৰে; [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) আৰু [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js)-এ ইয়াক ডিফ’ল্টভাৱে সক্ৰিয় কৰে।
- ৰিলিজ ট্ৰিমিং আৰু ডিবাগিংৰ ভাৰসাম্য: Release বিল্ডত `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` আৰু `--strip-*` সক্ৰিয় কৰি ডিবাগিং ছেগমেণ্ট আঁতৰোৱা হয়; Debug বিল্ডত ডিবাগিং ছিম্বল ৰাখিবলৈ `-O1 -g` ব্যৱহাৰ কৰা হয়, আৰু স্ক্ৰিপ্টে `--opt`-ৰ জৰিয়তে অপ্টিমাইজেচন লেভেল অভিষেপ কৰিব পাৰে।
- লিংক সময়ৰ ষ্ট্ৰিং অপ্টিমাইজেচন: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg)-এ `use-js-builtin-string` আৰু `imported-string-constants` সক্ৰিয় কৰে; `wasm_esm_integration_builtins`-ৰ সৈতে মিলি ই ষ্ট্ৰিং ব্ৰিজৰ ভলিউম হ্ৰাস কৰে।

## কনফিগাৰেচন ব্যাখ্যা

- টাৰ্গেট Worker নাম: ল’কেল `demo/cf/conf/cf/CF.js`-ত `CF_NAME` এক্সপ’ৰ্ট কৰক, অথবা এনভাৰনমেণ্ট ভেৰিয়েবল `CF_WORKER_NAME`-ৰ জৰিয়তে ইয়াক অভিষেপ কৰক; কনফিগাৰ কৰা নাথাকিলে [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js)-লৈ ফলবেক কৰা হয়।
- ইণ্টাৰফেচ ক্ৰেডেঞ্চেল: `~/.config/token/cf.js`-ত `CF_TOKEN` আৰু `CF_ID` এক্সপ’ৰ্ট কৰক।
- ডেটাবেছ আৰু কেছ পৰীক্ষা: `demo/cf/conf/cf/env.js`-ত অথবা পৰিৱেশ চলকত `PG_URL`, `VK_URL` সেট কৰক, একাধিক সমমান ন'ড ইংৰাজী কমাৰে পৃথক কৰিব, [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js)-এ এইবোৰক `secret_text` হিচাপে চিনাক্ত কৰি আপল'ড আৰু বাইণ্ড কৰিব

```sh
# একাধিক ন'ড সংযোগ-শৃংখলাৰ উদাহৰণ
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## চলাবলৈ আৰু ডিপ্লয় কৰিবলৈ

```sh
# demo/native আৰু demo/cf-ক অতিক্ৰম কৰা এণ্ড-টু-এণ্ড পৰীক্ষা চলাওক (SIMD128, RPC, কেপচা আৰু ফেইলওভাৰ পৰীক্ষা কৰে)
bun test ./demo/test.js

# স্থানীয় workerd ডেভেলপমেণ্ট ছাৰ্ভিচ আৰম্ভ কৰক (ডিফ'ল্টত http://127.0.0.1:18762-ত শুনে)
bun demo/cf/dev.js

# Debug আৰু Release অপ্টিমাইজেচন লেভেলত পৃথকে পৃথকে কম্পাইল কৰক
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# পেকেজ কৰি অপ্টিমাইজ কৰক, Cloudflare Workers-লৈ আপল'ড আৰু ডিপ্লয় কৰক আৰু অনলাইন যাচাই চলাওক
bun demo/cf/dist.js
```
