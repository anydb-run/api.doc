# log

ብዙ-መድረክ የተደራጀ የመዝገብ ላይብረሪ (`native`፣ `wasm`፣ `wasm-gc`፣ `js`ን ያግዛል)፣ ውስጣዊ ፓኬጅ ጥገኝነት ዜሮ፣ ሁሉም የጊዜ መለኪያዎች በሚሊሰከንድ ይቀርባሉ እና አንድ የአስርተኛ አካል ይይዛሉ (ለምሳሌ `ms=0.3`)፣ በሞዱል ስፔስ መሠረት ማጣራትን፣ ዘግይተው የሚመጡ ጥያቄዎች/ጥያቄዎችን በራስ-ሰር ወደ ማስጠንቀቂያ ማሳደግን ይደግፋል፣ እንዲሁም ከHTTP፣ `hix` RPC፣ PostgreSQL እና Valkey ጋር በተፈጥሯዊ ሁኔታ ይዋሃዳል።

## ዋና ባህሪያት

- **ብዙ-መድረክ ደህንነት ያለው ውጤት**፦ `native`/`js` በነባሪ ወደ መደበኛው ውጤት ይላካሉ፤ `wasm`/`wasm-gc` በነባሪ ባዶ አፈጻጸም ይሰጣሉ (`spectest`ን እንዳይያስገቡ)፤ በCloudflare Workers ሥር [hio/cf](https://github.com/anydb-run/api/tree/main/hio/cf) የአስተናጋጁን `console.debug`/`log`/`warn`/`error` በራስ-ሰር ያገናኛል።
- **የጊዜ መለኪያን ወደ አንድ ቅርጽ (ms፣ አንድ የአስርተኛ አካል ይይዛል) ማዋሃድ**፦ `@exec.now_us()` እና `@log.us_to_ms(...)`ን በመጠቀም የማይለወጥ የማይክሮሰከንድ ጊዜ ይመዘገባል፤ ከዚያም `@log.ms` እና `format_ms` በአንድ የአስርተኛ አካል የተቀነሰ የሚሊሰከንድ እሴት (ለምሳሌ `ms=0.3`፣ `ms=12.0`) ለማቅረብ ይጠቀማሉ።
- **የሁለት ቅርጾች ድጋፍ**፦ ለሰው የሚገባውን `Text` (`INFO  [http] method=GET path=/health status=200 ok=true ms=0.4`) እና አንድ-መስመር `Json` (`{"ts":...,"level":"info","scope":"http",...,"ms":0.4}`) ይደግፋል።
- **የስፔስ ደረጃ እና የዘግይቶ ገደብ**፦ የጠቅላላ `Level` (`Debug` / `Info` / `Warn` / `Error` / `Off`)፣ `set_scope_level` በመጠቀም በስፔስ የሚደረግ ቁጥጥር፣ እንዲሁም `set_slow_ms` ወይም የአካባቢ ተለዋዋጮችን (`LOG_LEVEL`፣ `LOG_FORMAT`፣ `LOG_MAX_LEN`፣ `LOG_SLOW_MS`፣ `LOG_HTTP_SLOW_MS`፣ `LOG_RPC_SLOW_MS`፣ `LOG_PG_SLOW_MS`፣ `LOG_VK_SLOW_MS`) ለማዋቀር ይደግፋል።
- **በመላው ሰንሰለት ራስ-ሰር መለያ ማስገባት**፦
  - **HTTP**፦ `@mw.TraceLog::with_log()` በራስ-ሰር `[http]` የጥያቄ ዘዴ (`GET`/`PUT`/`POST` ወዘተ)፣ መንገድ፣ የጥያቄ ተከታታይ፣ የሁኔታ ኮድ፣ `ok`፣ የደንበኛ IP እና የጊዜ መለኪያ `ms`ን ይመዘግባል።
  - **`hix` RPC**፦ `@core.RpcConfig::default().with_log()` ከ`hix/gen` ጋር ተደርጎ `[rpc]` የፈንክሽን ስም፣ የጥሪ ID፣ ከተፈታው በኋላ የጥያቄ መለኪያዎች (`#derive(Debug)`)፣ የምላሽ ሁኔታ እና የሁኔታ ኮድ፣ የንግድ ስህተት፣ `ok` እና የጊዜ መለኪያ `ms`ን በራስ-ሰር ይመዘግባል።
  - **PostgreSQL**፦ `@pg` በራስ-ሰር `[pg]` ኖድ፣ የዳታቤዝ ስም፣ SQL፣ የመለኪያዎች ዝርዝር፣ `ok`፣ ስህተት እና የጊዜ መለኪያ `ms`ን ይመዘግባል።
  - **Valkey**፦ `@vk` በራስ-ሰር `[vk]` ኖድ፣ ተዋጽኦ ወይም የፒፕላይን ማጠቃለያ፣ መለኪያዎች (`AUTH` እና `HELLO ... AUTH` ምስጢራዊ ቃላትን በራስ-ሰር ወደ `"***"` ይሸፍናል)፣ `ok`፣ ስህተት እና የጊዜ መለኪያ `ms`ን ይመዘግባል።

## ፈጣን መጀመሪያ

```moonbit
// የኮድ ማስጀመር (በነባሪ ደረጃው Off ነው፤ ለሙከራ እና ለመደበኛ ሙከራ ላይ ተጽዕኖ እንዳይኖረው)
@log.setup(level=Info, format=Text)
@log.set_slow_ms("pg", 50.0)

// ወይም ከአካባቢ ተለዋዋጮች ማስጀመር (ለምሳሌ LOG_LEVEL=info LOG_FORMAT=json)
@log.init_from_env(key => @env.get_env_var(key))
@log.set_clock(@exec.now_ms)
```
