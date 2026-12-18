# demo/cf

[hix/core](https://github.com/anydb-run/api/tree/main/hix/core) මත පදනම් වූ, Cloudflare Workers Wasm-GC තුළ ද්විමාන RPC සහ පරීක්ෂණ අංක අතුරුමුහුණත සඳහා පිටුපස උදාහරණ බැක්එන්ඩ් එකක්; `cloudflare:sockets` භාවිතයෙන් PostgreSQL සහ Valkey නෝඩ් සොයා බලයි (ස්ථිර ගොනු සත්කාරය නොකරයි).

ගතික ඉල්ලීම් JSPI නොවන කෝල්බැක් පාලකයක් හරහා MoonBit කොරුටින්වලට ඇතුළු වන අතර, මූලික පිවිසුමට සමාන ව්‍යාපාර මාර්ගෝපාය සහ බහු-නෝඩ් අසාර්ථකතා මාරුවීම සාක්ෂාත් කරයි.

ඉදිරිපස සම්බන්ධීකරණය (උදා: `Captcha.hix`) සඳහා, `~/rs/any/webc` තුළ `bun dev` ධාවනය කර, පෙරනිමි ලෙස `18762` පෝර්ට් එක නිරීක්ෂණය කරන `bun demo/cf/dev.js` සමඟ භාවිත කරන්න.

## ගෘහනිර්මාණය සහ නැවත භාවිතය

- බහු-ඉලක්ක පරීක්ෂණ අනුවර්තන පුස්තකාලය [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): `PG_URL` සහ `VK_URL` විශ්ලේෂණය හා බහු-නෝඩ් ගවේෂණ තර්කය වසා ඇති අතර, මෙම උදාහරණය සහ [demo/native](https://github.com/anydb-run/api/tree/main/demo/native) යන දෙකටම සාමාන්‍යයෙන් කැඳවිය හැකිය
- ප්‍රවේශ ග්ලූ [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): මොඩියුල් ආරම්භ කිරීමේදී `@cf_sock.init_cf_sockets()`, `@demo_db.register()` සහ මාර්ගගත කාරක කර්මාන්තශාලාව ලියාපදිංචි කර, පෝෂකයට `cf_on` සහ `http_start` අපනයනය කරයි
- සොකට් පාලක පිවිසුම [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): පිරිසිදු HTTP පාලකය මත `cloudflare:sockets` සවි කර, [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) මඟින් ඉල්ලීම් සෘජුවම පාලක ස්තරයට යවයි
- සාමාන්‍ය ස්ක්‍රිප්ට් සහ පරීක්ෂණ සහාය: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) බයිනරි ෆ්‍රේම් කේතනය/විකේතනය සහ ශ්‍රිත හැඳුනුම් විශ්ලේෂණය සඳහා වගකී, [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) `workerd` ක්‍රියාත්මක වීමේ නිෂ්පාදන පෙරළිය සකසයි, [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) ප්‍රාදේශීය අනුකරණ සේවාවක් සපයයි

## කාර්යසාධනය සහ ප්‍රමාණ ප්‍රශස්තිකරණය

- ඇතුළත් SIMD128 නියමයන්: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) `wasm` සහ `wasm-gc` ඉලක්ක සඳහා [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) සක්‍රිය කර, `@simd` දෛශික නියමයන් භාවිතයෙන් බෆර් බයිට් සෙවීම වේගවත් කරයි
- එකම ප්‍රශස්තිකරණ පෙරසැකසුම: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) සහ [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) Cloudflare Workers විසින් සහාය දක්වන ලක්ෂණ කට්ටලය පවත්වාගෙන යන අතර, [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) සහ [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js) මඟින් ඩිෆෝල්ට්වයෙන් සක්‍රිය කරයි
- නිකුත් කිරීමේ කප්පාදුව සහ දෝෂ නිරාකරණ සමතුලිතතාව: Release ගොඩනැගීමේදී `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` සහ `--strip-*` සක්‍රිය කර දෝෂ නිරාකරණ කොටස් ඉවත් කරයි; Debug ගොඩනැගීමේදී `-O1 -g` භාවිතයෙන් දෝෂ නිරාකරණ සංකේත පවත්වාගෙන යන අතර, ස්ක්‍රිප්ට් මඟින් `--opt` භාවිතයෙන් ප්‍රශස්තිකරණ මට්ටම ආවරණය කළ හැකිය
- සබැඳි කාලීන තන්තු ප්‍රශස්තිකරණය: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) `use-js-builtin-string` සහ `imported-string-constants` සක්‍රිය කර, `wasm_esm_integration_builtins` සමඟ එක්ව තන්තු පාලමේ ප්‍රමාණය අඩු කරයි

## සැකසුම් පැහැදිලි කිරීම්

- ඉලක්ක Worker නාමය: ප්‍රාදේශීය `demo/cf/conf/cf/CF.js` තුළ `CF_NAME` අපනයනය කරන්න, නැතහොත් පරිසර විචල්‍යය `CF_WORKER_NAME` මඟින් ආවරණය කරන්න; සැකසුම් නොකළහොත් [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js) වෙත ආපසු හැරෙයි
- අතුරුමුහුණත් සහතික: `~/.config/token/cf.js` තුළ `CF_TOKEN` සහ `CF_ID` අපනයනය කරන්න
- දත්ත සමුදාය සහ කැෂ් සොයා බැලීම: `demo/cf/conf/cf/env.js` හෝ පරිසර විචල්‍ය මඟින් `PG_URL`, `VK_URL` සකසන්න. සමාන නෝඩ් කිහිපයක් සඳහා ඉංග්‍රීසි කොමා වෙන් කරන්න. [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) මඟින් ඒවා `secret_text` ලෙස හඳුනාගෙන උඩුගත බැඳීම සිදු කරයි

```sh
# නෝඩ් කිහිපයක සම්බන්ධතා පෙළ උදාහරණය
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## ක්‍රියාත්මක කිරීම සහ ස්ථානගත කිරීම

```sh
# demo/native සහ demo/cf වෙත විස්තාරණය වන අන්ත-අන්ත පරීක්ෂණ ධාවනය කරන්න (SIMD128, RPC, පරීක්ෂණ අංක සහ අසාර්ථකතා මාරුවීම පරීක්ෂා කරයි)
bun test ./demo/test.js

# ප්‍රාදේශීය workerd සංවර්ධන සේවාව ආරම්භ කරන්න (පෙරනිමි: http://127.0.0.1:18762 නිරීක්ෂණය)
bun demo/cf/dev.js

# Debug සහ Release ප්‍රශස්තිකරණ මට්ටම් වලින් ප්‍රතිදාන වෙන වෙනිව සංකේතනය කරන්න
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# පැකේජ කර ප්‍රශස්තිකරණය කර, Cloudflare Workers වෙත උඩුගත කර ස්ථානගත කර, ඔන්ලයින් පරීක්ෂණය ක්‍රියාත්මක කරන්න
bun demo/cf/dist.js
```
