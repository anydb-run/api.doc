# demo/cf

نموونەیەکی بەشی دواوەی جێبەجێکردنی ڕووکاری RPCی بایناری و کۆدی پشتڕاستکردنەوە لەسەر Cloudflare Workers Wasm-GC، کە لەسەر بنەمای [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) دروستکراوە، و بە `cloudflare:sockets` گرێکانی PostgreSQL و Valkey دەپشکنێت (فایلە جێگیرەکان هۆست ناکات).

داواکارییە دینامیکییەکان بە پلەبەندییەکی ڕایبەگۆڕی JSPI-نە دەگەنە کۆروتینەکانی MoonBit، و ڕێڕەوی کارکردن و گواستنەوەی شکستی چەندگرێکی هاوشێوەی دەروازەی ڕەسەن جێبەجێ دەکەن.

بۆ هەماهەنگی پێشەوە (وەک `Captcha.hix`)، لە `~/rs/any/webc` فەرمانی `bun dev` جێبەجێ بکە، لەگەڵ `bun demo/cf/dev.js` کە بە شێوەی بنەڕەتی لە پۆرتی `18762` گوێگرە، بەکاربهێنە.

## پێکهاتە و دووبارە بەکارهێنان

- کتێبخانەی گونجاندنی پڕۆب بۆ ئامانجە جیاوازەکان [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): شیکردنەوەی `PG_URL` و `VK_URL` و لۆجیکی دۆزینەوەی چەند گرێک دەپێچێتەوە، بۆ ئەوەی ئەم نموونەیە و [demo/native](https://github.com/anydb-run/api/tree/main/demo/native) هەردوویان پێکیان بەکاربهێنن
- چەسپاندنی خاڵی دەستپێک [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): لە کاتی دەستپێکردنی مۆدیولدا `@cf_sock.init_cf_sockets()`، `@demo_db.register()` و کارگەی ڕێڕەو تۆمار دەکات، هەروەها بۆ میزبان `cf_on` و `http_start` دەردەهێنێت
- دەروازەی پلەبەندیی سۆکێت [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): لەسەر بنەمای پلەبەندیی تەنها HTTP، `cloudflare:sockets` دادەنێت، و [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) داواکارییەکان ڕاستەوخۆ دەنێرێتەوە بۆ چینەکی پلەبەندی
- اسکریپتە گشتییەکان و یارمەتیدانی تاقیکردنەوە: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) بەرپرسیارە لە کۆدکردن و شیکردنەوەی فرێمە باینرییەکان و ناسنامەی فانکشنەکان، [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) دایرێکتۆری کارکردنی `workerd` پێک دەهێنێت، [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) خزمەتگوزارییەکی شبیه‌سازیی ناوخۆیی دابین دەکات

## باشترکردنی کارایی و قەبارە

- فەرمانە SIMD128 ناوخۆییەکان: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) لە ئامانجەکانی `wasm` و `wasm-gc`دا [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) چالاک دەکات، بە یارمەتیی فەرمانە ڤێکتەرییەکانی `@simd` خێرایی بەدۆزینەوەی بایتەکانی بوفەر زیاد دەکات
- پێش‌ڕێکخستنی یەکگرتووی باشترکردن: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) و [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) کۆمەڵە تایبەتمەندییە پشتگیریکراوەکانی Cloudflare Workers ڕێک دەخەن، و [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) و [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js) بە شێوەی بنەڕەتی چالاک دەکرێن
- هاوسەنگکردنی بڕینەوەی بڵاوکردنەوە و هەڵەدۆزینەوە: دروستکردنی Release تایبەتمەندییەکانی `--closed-world`، `--type-finalizing`، `--type-merging`، `--optimize-casts`، `--gufa-optimizing`، `-Oz` و `--strip-*` چالاک دەکات بۆ لابردنی بەشەکانی هەڵەدۆزینەوە؛ دروستکردنی Debug بە `-O1 -g` هێماکانی هەڵەدۆزینەوە دەپارێزێت، و اسکریپتەکە پشتگیری لە `--opt` دەکات بۆ گۆڕینی ئاستی باشترکردن
- باشترکردنی زنجیرەنووسییەکان لە کاتی بەستندا: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) تایبەتمەندییەکانی `use-js-builtin-string` و `imported-string-constants` چالاک دەکات، لەگەڵ `wasm_esm_integration_builtins` بۆ کەمکردنەوەی قەبارەی پلەی گەڕاندنەوەی زنجیرەنووسییەکان

## ڕوونکردنەوەی ڕێکخستنەکان

- ناوی Workerی ئامانج: لە `demo/cf/conf/cf/CF.js`ی ناوخۆیی `CF_NAME` دەربهێنە، یان بە گۆڕاوی ژینگەیی `CF_WORKER_NAME` جێگۆڕکێی پێ بکە؛ ئەگەر ڕێک نەخرابێت، بگەڕێتەوە بۆ [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js)
- هەژمارنامەی ڕووکار: لە `~/.config/token/cf.js`دا `CF_TOKEN` و `CF_ID` دەربهێنە
- دۆزینەوەی داتابەیس و کاش: لە `demo/cf/conf/cf/env.js` یان لە گۆڕاوەکانی ژینگە `PG_URL` و `VK_URL` دیاری بکە؛ بۆ چەند گرێی هاوتەریب، بە کۆمای ئینگلیزیان جیابکەرەوە، [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) ئەوان دەناسێتەوە وەک `secret_text` و بۆ بارکردنی بەستەر بەکاردەهێنرێت

```sh
# نموونەی زنجیرەی پەیوەندی بۆ چەند گرێ
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## جێبەجێکردن و جێگیرکردن

```sh
# تاقیکردنەوەی کۆتایی-بە-کۆتایی کە demo/native و demo/cf دەپۆڕێت جێبەجێ بکە (SIMD128، RPC، کۆدی پشتڕاستکردنەوە و گواستنەوەی شکست پشتڕاست بکەرەوە)
bun test ./demo/test.js

# خزمەتگوزاریی گەشەپێدانی workerdی ناوخۆیی دەست پێ بکە (بە شێوەی بنەڕەتی لە http://127.0.0.1:18762 گوێگرە)
bun demo/cf/dev.js

# بە جیا بە ئاستەکانی باشکردنی Debug و Release بەرهەمەکان کۆمپایل بکە
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# پاکەتکردن و باشکردن، بارکردن و جێگیرکردن لە Cloudflare Workers و جێبەجێکردنی تاقیکردنەوەی ئۆنلاین
bun demo/cf/dist.js
```
