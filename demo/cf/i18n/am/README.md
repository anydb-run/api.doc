# demo/cf

በ [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) ላይ የተመሠረተ፣ በ Cloudflare Workers Wasm-GC ላይ የሚሠራ የባይነሪ RPC እና የማረጋገጫ ኮድ ኢንተርፌስ የኋላ ማዕከል ምሳሌ፤ በ `cloudflare:sockets` የ PostgreSQL እና Valkey ኖዶችን ይመረምራል (የቋሚ ፋይሎችን አያስተናግድም)።

ዳይናሚክ ጥያቄዎች በ JSPI ያልሆነ የካልባክ ብሪጅ አማካይነት ወደ MoonBit ኮሪቲን ይገባሉ፣ ከቶሎ የገቢያው ጋር የሚመሳሰል የንግድ መንገድ ማውጭን እና በብዙ ኖዶች መካከል የመሳሳት ሽግግርን ያሳድራል።

ለፊት ማዕከል ጋራ ማስተካከያ (ለምሳሌ `Captcha.hix`)፣ በ `~/rs/any/webc` ውስጥ `bun dev`ን ያስጀምሩ፣ በመደበኛነት `18762`ን የሚከታተለውን `bun demo/cf/dev.js` ጋር በመጠቀም ይሠራል።

## አርክቴክቸርና ዳግም አጠቃቀም

- ከጎድና ጎድና የመመርመሪያ ማስተካከያ ላይብረሪ [demo/db](https://github.com/anydb-run/api/tree/main/demo/db)፦ `PG_URL` እና `VK_URL` ትንታኔን እና የብዙ ኖድ መመርመሪያ ሀሳብን በመሸፈን፣ ለዚህ ምሳሌ እና [demo/native](https://github.com/anydb-run/api/tree/main/demo/native) በጋራ እንዲጠቀሙበት ይሰጣል
- የመግቢያ ገብጊብ ኮድ [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt)፦ ሞዱሉ በሚጀምርበት ጊዜ `@cf_sock.init_cf_sockets()`፣ `@demo_db.register()` እና የመስመር ማመራት ፋክቶሪን ይመዘግባል፤ እንዲሁም ለአስተናጋጁ `cf_on` እና `http_start`ን ያውጣል
- የሶኬት ብሪጅ የገቢያ [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js)፦ በንጹሕ HTTP ብሪጅ መሠረት `cloudflare:sockets`ን ይጫናል፣ [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) ጥያቄዎቹን በቀጥታ ወደ ብሪጅ ሽፋኑ ይላካል
- የጋራ ስክሪፕቶችና የሙከራ እርዳታዎች፦ [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) የባይነሪ ፍሬም ኢንኮዲንግ/ዲኮዲንግን እና የፋንክሽን መለያ ትንታኔን ይሰራል፣ [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) የ `workerd` የሥራ ዳይሬክቶሪን ይገነባል፣ [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) የአካባቢ ማስመሰያ አገልግሎት ይሰጣል

## የአፈጻጸምና የመጠን ማሻሻያ

- ውስጥ የተካተቱ SIMD128 ትእዛዞች፦ [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) ለ `wasm` እና `wasm-gc` ዒላማዎች [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm)ን ያስችላል፣ በ `@simd` ቬክተር ትእዛዞች የቆርጫ ባይቶችን ማግኘትን ያፋጥናል
- አንድ የተዋሃደ የማሻሻያ ቅድመ-ቅንብር፦ [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) እና [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) በ Cloudflare Workers የሚደገፉ ባህሪያትን ይጠብቃሉ፤ እንዲሁም በ [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) እና [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js) በነባሪነት ይሰራሉ
- ለቀረጽና ለማስተካከያ መካከል ሚዛን፦ የRelease ግንባታ `--closed-world`፣ `--type-finalizing`፣ `--type-merging`፣ `--optimize-casts`፣ `--gufa-optimizing`፣ `-Oz` እና `--strip-*`ን በማስነሳት የማስተካከያ ክፍሎችን ያስወግዳል፤ የDebug ግንባታ ደግሞ `-O1 -g`ን በመጠቀም የማስተካከያ ምልክቶችን ይጠብቃል፣ ስክሪፑ ደግሞ `--opt`ን በመጠቀም የማሻሻያ ደረጃን ለመለወጥ ይችላል
- በማያያዝ ጊዜ የስትሪንግ ማሻሻያ፦ [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) `use-js-builtin-string` እና `imported-string-constants`ን ያስችላል፤ ከ `wasm_esm_integration_builtins` ጋር ተደምሮ የስትሪንግ መሽገር መጠንን ይቀንሳል

## የቅንብር መግለጫ

- የዒላማ Worker ስም፦ በአካባቢው `demo/cf/conf/cf/CF.js` ውስጥ `CF_NAME`ን ያውጡ፤ ወይም በአካባቢ ተለዋዋጭ `CF_WORKER_NAME` ይለውጡት፤ ካልተቀናበረ ደግሞ ወደ [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js) ይመለሳል
- የመገናኛ መረጃ፦ በ `~/.config/token/cf.js` ውስጥ `CF_TOKEN` እና `CF_ID`ን ያውጡ
- የዳታቤዝና የካሽ ምርመራ፦ በ `demo/cf/conf/cf/env.js` ወይም በአካባቢ ተለዋዋጮች `PG_URL` እና `VK_URL` ይግለጹ፤ ብዙ ተመሳሳይ ኖዶችን በእንግሊዝኛ ኮማ ይለያዩ። [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) ግን እነዚህን እንደ `secret_text` የማጫወቻ ቅርጫት ይለያል

```sh
# የብዙ-ኖድ የማገናኛ ሰንጠረዥ ምሳሌ
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## ማስኬድና ማስተዋወቅ

```sh
# የ demo/native እና demo/cfን የሚሸፍን የጫፍ-እስከ-ጫፍ ሙከራ ያከናውን (SIMD128፣ RPC፣ የማረጋገጫ ኮድ እና የመሳሳት ሽግግርን ያረጋግጣል)
bun test ./demo/test.js

# የአካባቢ workerd የልማት አገልጋይን አስጀምር (በመደበኛነት http://127.0.0.1:18762ን ይከታተላል)
bun demo/cf/dev.js

# በ Debug እና በ Release የማሻሻያ ደረጃዎች ጋር በተናጠል አሰራጩ
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# ሙሉታት አድርገህ ያስፋፋ፣ ወደ Cloudflare Workers ጭስ አቅል ብሎ አስገባ፣ እና በቀጥታ ማረጋገጫ አካሂድ
bun demo/cf/dist.js
```
