# demo/cf

[hix/core](https://github.com/anydb-run/api/tree/main/hix/core)-ভিত্তিক, Cloudflare Workers Wasm-GC-এ বাইনারি RPC ও ক্যাপচা ইন্টারফেস চালানোর ব্যাকএন্ড উদাহরণ; `cloudflare:sockets` দিয়ে PostgreSQL ও Valkey নোড সনাক্ত করে (স্থির ফাইল হোস্ট করে না)।

ডাইনামিক অনুরোধ JSPI-বহির্ভূত কলব্যাক ব্রিজের মাধ্যমে MoonBit কোরুটিনে প্রবেশ করে, নেটিভ এন্ট্রির সঙ্গে সামঞ্জস্যপূর্ণ ব্যবসায়িক রুটিং ও মাল্টি-নোড ফল্ট-ওভার সাইটিং সম্পন্ন করে।

ফ্রন্টএন্ড সমন্বিত ডিবাগিংয়ের জন্য (যেমন `Captcha.hix`) `~/rs/any/webc`-এ `bun dev` চালান এবং ডিফল্টভাবে `18762` পোর্টে লিসেন করা `bun demo/cf/dev.js`-এর সঙ্গে ব্যবহার করুন।

## আর্কিটেকচার ও পুনঃব্যবহার

- ক্রস-টার্গেট প্রোব অ্যাডাপ্টেশন লাইব্রেরি [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): `PG_URL` ও `VK_URL` পার্সিং এবং একাধিক নোড প্রোবিং লজিক এনক্যাপসুলেট করে, এই উদাহরণ ও [demo/native](https://github.com/anydb-run/api/tree/main/demo/native) উভয়ের জন্য সাধারণ কল হিসেবে ব্যবহৃত হয়
- এন্ট্রি গ্লু [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): মডিউল ইনিশিয়ালাইজেশনে `@cf_sock.init_cf_sockets()`, `@demo_db.register()` এবং রুটিং ফ্যাক্টরি রেজিস্টার করে, সঙ্গে হোস্টের প্রতি `cf_on` ও `http_start` এক্সপোর্ট করে
- সকেট ব্রিজ এন্ট্রি [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): শুধু HTTP ব্রিজের ওপর `cloudflare:sockets` সংযুক্ত করে, [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) অনুরোধ সরাসরি ব্রিজ লেয়ারে ফরোয়ার্ড করে
- সাধারণ স্ক্রিপ্ট ও পরীক্ষা-সহায়ক: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) বাইনারি ফ্রেম এনকোডিং-ডিকোডিং ও ফাংশন আইডেন্টিফায়ার পার্সিংয়ের দায়িত্বে, [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) `workerd` রান ডিরেক্টরি সমন্বয় করে, [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) স্থানীয় সিমুলেটেড সার্ভিস সরবরাহ করে

## কর্মদক্ষতা ও আকার অনুকূলন

- ইনলাইন SIMD128 নির্দেশিকা: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) `wasm` ও `wasm-gc` টার্গেটে [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) সক্রিয় করে, `@simd` ভেক্টর নির্দেশিকার সাহায্যে বাফারের বাইট রিট্রিভাল দ্রুত করে
- একীকৃত অপ্টিমাইজেশন প্রিসেট: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) ও [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) Cloudflare Workers-এ সমর্থিত ফিচার সেট বজায় রাখে, আর [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) ও [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js) তে ডিফল্টভাবে সক্রিয় করা হয়
- রিলিজ ট্রিমিং ও ডিবাগিং ভারসাম্য: Release বিল্ডে `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` ও `--strip-*` সক্রিয় করে ডিবাগিং সেকশন অপসারণ করা হয়; Debug বিল্ডে `-O1 -g` ব্যবহার করে ডিবাগিং সিম্বল সংরক্ষণ করা হয়, স্ক্রিপ্ট `--opt` দিয়ে অপ্টিমাইজেশন লেভেল ওভাররাইট সাপোর্ট করে
- লিংক টাইম স্ট্রিং অপ্টিমাইজেশন: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) `use-js-builtin-string` ও `imported-string-constants` সক্রিয় করে, `wasm_esm_integration_builtins`-এর সাথে মিলিয়ে স্ট্রিং ব্রিজিং-এর আকার কমায়

## কনফিগারেশন নির্দেশিকা

- টার্গেট Worker-এর নাম: লোকাল `demo/cf/conf/cf/CF.js`-এ `CF_NAME` এক্সপোর্ট করুন, অথবা পরিবেশ চলক `CF_WORKER_NAME` দিয়ে ওভাররাইট করুন; কনফিগার করা না থাকলে [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js)-এ ফিরে যায়
- ইন্টারফেস ক্রেডেনশিয়াল: `~/.config/token/cf.js`-এ `CF_TOKEN` ও `CF_ID` এক্সপোর্ট করুন
- ডেটাবেস ও ক্যাশ ডিটেকশন: `demo/cf/conf/cf/env.js`-এ বা এনভায়রনমেন্ট ভ্যারিয়েবলে `PG_URL`, `VK_URL` সেট করুন; একাধিক পিয়ার নোড ইংরেজি কমার্স দিয়ে আলাদা করুন, [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) এটিকে `secret_text` হিসেবে চিহ্নিত করে আপলোড বাইন্ডিং করে

```sh
# মাল্টি-নোড কানেকশন স্ট্রিং উদাহরণ
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## চালাতে ও ডিপ্লয় করা

```sh
# demo/native ও demo/cf-কে কভার করে এন্ড-টু-এন্ড টেস্ট চালায় (SIMD128, RPC, ক্যাপচা ও ফল্ট-ওভার সাইটিং যাচাই করে)
bun test ./demo/test.js

# স্থানীয় workerd ডেভেলপমেন্ট সার্ভার চালু করে (ডিফল্টভাবে http://127.0.0.1:18762-এ লিসেন করে)
bun demo/cf/dev.js

# Debug ও Release অপটিমাইজেশন লেভেলে আর্টিফ্যাক্ট কম্পাইল করুন
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# প্যাকেজ ও অপটিমাইজ করে Cloudflare Workers-এ আপলোড-ডিপ্লয় করুন এবং প্রোডাকশন ভ্যালিডেশন চালান
bun demo/cf/dist.js
```
