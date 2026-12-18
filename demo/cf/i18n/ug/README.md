# demo/cf

[hix/core](https://github.com/anydb-run/api/tree/main/hix/core) ئاساسىدا Cloudflare Workers Wasm-GC مۇھىتىدە ئىككىلىك RPC ۋە تەكشۈرۈش رەقەمى ئىنترفەيسىنى ئىجرا قىلىدىغان كەينى قىسىم مىسالى؛ ھەمدە `cloudflare:sockets` ئارقىلىق PostgreSQL بىلەن Valkey تۈگۈنلىرىنى بايقايدۇ (تۇراقلىق ھۆججەتلەرنى مۇلازىمەتكە تەمىن قىلمايدۇ).

دىنامىك سوراشلار JSPI بولمىغان قايتۇرما كۆۋرۈك ئارقىلىق MoonBit قوشمەھجىلىرىغا كىرىدۇ، تەبىئىي كىرىش نۇقتىسى بىلەن ئوخشاش سودا يوللاش ۋە كۆپ تۈگۈنلۈك خاتالىقتىن ئالماشتۇرۇشنى ئەمەلگە ئاشۇرىدۇ.

ئالدى تەرەپ بىرلىك تەكشۈرۈشتە (مەسىلەن `Captcha.hix`) `~/rs/any/webc` دا `bun dev` نى ئىجرا قىلىپ، كۆڭۈلدىكى ھالەتتە `18762` پورتىنى كۈتىدىغان `bun demo/cf/dev.js` بىلەن بىرلىكتە ئىشلىتىڭ.

## قۇرۇلمىسى ۋە قايتا ئىشلىتىلىشى

- نىشانلار ئارا سىناق ماسلاشتۇرۇش كۇتۈپخانىسى [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): `PG_URL` ۋە `VK_URL` تەھلىل قىلىش ۋە كۆپ تۈگۈنلۈك بايقاش لوگىكىسىنى قاپلايدۇ، بۇ مىسال ۋە [demo/native](https://github.com/anydb-run/api/tree/main/demo/native) تەرىپىدىن ئورتاق چاقىرىلىدۇ
- كىرىش نۇقتىسى يېپىشما قىسمى [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): مودۇل دەسلەپلەشتۈرۈلگەندە `@cf_sock.init_cf_sockets()`، `@demo_db.register()` ۋە يوللاش زاۋۇتىنى تىزىمغا ئالىدۇ، ھەمدە ھاستا سىستېمىغا `cf_on` ۋە `http_start` نى چىقىرىدۇ
- سوكت كۆۋرۈك كىرىش نۇقتىسى [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): ساپ HTTP كۆۋرۈكى ئاساسىدا `cloudflare:sockets` نى ئورنىتىدۇ؛ [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) ئارقىلىق سوراشلارنى بىۋاسىتە كۆۋرۈك قاتلىمىغا يوللايدۇ.
- ئاممىي سىكۇپتلار ۋە سىناق ياردەمچىلىرى: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) ئىككىلىك رامكا كودلاش-كود ئېچىش ۋە فۇنكسىيە بەلگىسىنى تەھلىل قىلىشقا مەسئۇل، [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) `workerd` ئىجرا ھوزۇرىنى قۇراشتۇرىدۇ، [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) يەرلىك تەقلىدىي مۇلازىمەت تەمىنلەيدۇ

## ئىقتىدار ۋە ھەجىم ئەلالاشتۇرۇشى

- ئىچكى SIMD128 يېتەكلىرى: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) `wasm` ۋە `wasm-gc` نىشانلىرىدا [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) نى قوزغىتىدۇ، `@simd` ۋېكتور يېتەكلىرى ئارقىلىق بوفېر بايتلىرىنى ئىزدەشنى تېزلىتىدۇ
- بىرلىك ئەلالاشتۇرۇش ئالدىن تەڭشىكى: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) ۋە [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) Cloudflare Workers نى قوللايدىغان ئالاھىدىلىكلەر توپلىمىنى ساقلايدۇ، [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) ۋە [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js) سۈكۈتەن قوزغىتىدۇ
- تارقىتىش قىسقارتىلىشى بىلەن تەكشۈرۈش تەڭپۇڭلۇقى: Release قۇرۇلۇشىدا `--closed-world`، `--type-finalizing`، `--type-merging`، `--optimize-casts`، `--gufa-optimizing`، `-Oz` ۋە `--strip-*` قوزغىتىلىپ تەكشۈرۈش بۆلەكلىرى كېسىۋېتىلىدۇ؛ Debug قۇرۇلۇشىدا `-O1 -g` ئىشلىتىلىپ تەكشۈرۈش بەلگىلىرى ساقلىنىدۇ، سىكۇپت `--opt` ئارقىلىق ئەلالاشتۇرۇش دەرىجىسىنى ئالماشتۇرۇشنى قوللايدۇ
- ئۇلانما باسقۇچىدىكى ئۇزۇنلۇق ئەلالاشتۇرۇشى: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) `use-js-builtin-string` ۋە `imported-string-constants` نى قوزغىتىدۇ، `wasm_esm_integration_builtins` بىلەن بىرلەشتۈرۈلۈپ ئۇزۇنلۇق كۆۋرۈكىنىڭ ھەجىمىنى كىچىكلەتكۈزىدۇ

## تەڭشەك چۈشەندۈرۈشى

- نىشان Worker نامى: يەرلىك `demo/cf/conf/cf/CF.js` دىن `CF_NAME` نى ئېكسپورت قىلىڭ ياكى مۇھىت ئۆزگەرگۈچىسى `CF_WORKER_NAME` ئارقىلىق ئالماشتۇرۇڭ؛ تەڭشەلمىگەن ئەھۋالدا [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js) غا قايتىدۇ
- ئارايۈز ئىسپاتلىق ماتېرىياللىرى: `~/.config/token/cf.js` دىن `CF_TOKEN` ۋە `CF_ID` نى ئېكسپورت قىلىڭ
- سانلىق مەلۇمات ئامبىرى ۋە سۈرئەت ساقلىغۇچنى بايقاش: `demo/cf/conf/cf/env.js` ياكى مۇھىت ئۆزگەرگۈچىسىدە `PG_URL`، `VK_URL` نى تەڭشەڭ؛ بىر تەرەپلىمە نودىلار ئىنگلىزچە ئۇتۇر بىلەن ئايرىلىدۇ، [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) ئۇلارنى `secret_text` دەپ تونۇپ يۆتكەش باغلىنىشىنى ئورۇنلاشتۇرىدۇ

```sh
# كۆپ نودىلىق ئۇلىنىش قاتارى مىسالى
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## يۈرگۈزۈش ۋە ئورۇنلاشتۇرۇش

```sh
# demo/native بىلەن demo/cf نى قاپلايدىغان ئۇچتىن-ئۇچقىچە سىناقنى ئىجرا قىلىدۇ (SIMD128، RPC، تەكشۈرۈش رەقەمى ۋە خاتالىقتىن ئالماشتۇرۇشنى دەلىللەيدۇ)
bun test ./demo/test.js

# يەرلىك workerd تەرەققىيات مۇلازىمىتىنى قوزغىتىدۇ (كۆڭۈلدىكى ھالەتتە http://127.0.0.1:18762 نى كۈتىدۇ)
bun demo/cf/dev.js

# Debug ۋە Release ياخشىلاش دەرىجىلىرىدە مەھسۇلاتلارنى ئايرىم كومپىلياتسىيە قىلىڭ
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# ياخشىلاپ پاكەتلەڭ، Cloudflare Workers غا يۆتكەپ ئورۇنلاشتۇرۇڭ ۋە توردا تەكشۈرۈشنى يۈرگۈزۈڭ
bun demo/cf/dist.js
```
