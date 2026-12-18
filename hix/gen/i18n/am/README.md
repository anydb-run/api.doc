# hix/gen

`hix` RPC የኮድ ማመንጫ፣ ከአገልጋይ API ምንጭ ኮድ በራሱ የMoonBit የመንገድ ስርጭት ኮድን እና የፊት ገጽ JS/TS የጥሪ መሠረት ኮድን ይፈጥራል።

በተወሰነ ዳይሬክቶሪ ውስጥ ያሉትን የMoonBit `pub async fn` መገናኛዎች እና `#icode._` የውሂብ ዓይነቶች በመመርመር፣ የተረጋጉ የቁጥር ፈንክሽን IDዎችን በራሱ ይመድባል እና ይቀምጣል (የተሰረዙ ፈንክሽኖችን የሚወክሉ ቦታዎችንም ይጠብቃል)፤ በተጨማሪም `icode` ኢንኮደር/ዲኮደር፣ የአገልጋይ `RpcHandler` አዳፕተር እና የፊት ገጽ የውሂብ ዓይነት መግለጫዎችን ያመነጫል።

የአገልጋይ የሥራ ጊዜ ማስገቢያን ለማየት [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) ይመልከቱ፤ የፕሮቶኮል ትርጓሜዎችን ለማየት ደግሞ [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) ይመልከቱ።

## የሥራ ዘዴ

ይህ መሣሪያ በNative ግብ ላይ ብቻ ሲገነባ ይሠራል፤ የመመርመሪያ ዳይሬክቶሪውን እና የውጤት መንገዱን በኮማንድ ላይን መለኪያዎች ይወስኑ፦

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

የተለመዱ የኮማንድ ላይን መለኪያዎች ማብራሪያ፦

- `--api <dir>`፦ ለመመርመር የሚውል የAPI ግሩፕ ሥር ዳይሬክቶሪ፤ መነሻ እሴቱ `api` ነው።
- `--gen <dir>`፦ ለሚፈጠረው የMoonBit ስርጭት ኮድ የውጤት ዳይሬክቶሪ፤ መነሻ እሴቱ `gen` ነው።
- `--js <dir>`፦ ለሚፈጠሩት JS እና `.d.ts` የደንበር ኮዶች ዳይሬክቶሪ፤ መነሻ እሴቱ `web/ui` ነው።
- `--pkg-prefix <mod/path>`፦ የAPI ግሩፕ ፓኬጅ ሙሉ የሞዱል ቅድመ ቅጥያ (ግድገዳ፤ ለምሳሌ `anydb/api/demo/app/api`)።
- `--write-pkg`፦ `<gen>/moon.pkg`ን በግድ ይፈጠራል (በመደበኛነት ይህ ፋይል ሲጠፋ ብቻ ይፈጠራል)።
- `-h` / `--help`፦ የኮማንድ ላይን አጠቃቀም መመሪያን ያሳያል።

## የመመርመሪያ ስምምነቶች እና ውጤቶች

### የሚለዩ የመለኪያ ሚናዎች

ማመንጫው በ`pub async fn` የመለኪያ ዓይነቶች መሠረት የሥራ ጊዜ ዐውድን በራሱ ያስገባል ወይም በመስመር ላይ ያሉ መለኪያዎችን ይፈታል፦

- `@core.Ctx` / `@core.SetCookie` / `@core.SetHeader`፦ የጥሪ ዐውድን እና የምላሽ ራስ/Cookie የመጻፍ አስገቢዎችን ያስገባል (ሆኖ `SetCookie` ወይም `SetHeader` ሲገለጽ `writes_head: true` በራሱ ይመለከታል)።
- `@core.StreamTx[T]`፦ ፈንክሽኑን እንደ ፍሰት መገናኛ (`is_stream: true`) ይመለከታል እና የፍሰት ላኪን ይሸፍናል።
- `@cookie.DeviceId` / `@cookie.Uid` / `@cookie.GuestUid` / `@captcha.Captcha` / `@core.ClientIp`፦ በፍላጎት አሲንክሮናስ አውጪዎችን ያስገባል እና በፊት ገጽ ላይ ተዛማጅ የማረጋገጫ ወይም የማረጋገጫ ኮድ ትስስሮችን ይፈጥራል።
- ሌሎች መደበኛ መለኪያዎች፦ እንደ በመስመር ላይ የሚመጡ ግብዓቶች ይታያሉ እና ተዛማጅ የ`icode` ዲኮደር ይፈጠራል።

### የሚፈጠሩ ፋይሎች ማብራሪያ

- `<api>/<group>/*.icode.mbt`፦ በAPI ምንጭ ኮድ ውስጥ `#icode._` ተሰይሞለት ለሚገኙ ዓይነቶች ኢንኮደር/ዲኮደር ይፈጥራል።
- `<gen>/func.mbt`፦ የ`FUNC_<GROUP>_<FUNC>` ቋሚ ማዛወሪያዎችን እና `// removed: ...` የታሪክ ቦታ አስተያየቶችን ይቀምጣል።
- `<gen>/<group>.mbt` እና `<gen>/<group>.icode.mbt`፦ ለእያንዳንዱ ግሩፕ የ`RpcHandler` እውነተኛ ሥራ፣ የአገልጋይ ገንቢ እና የብዙ መለኪያዎች ዲኮደር ይፈጥራል።
- `<gen>/mount.mbt` እና `<gen>/moon.pkg`፦ ለሁሉም `PUT /<group>` መንገዶች በአንድ ጊዜ የሚገጠሙትን `mount` ፈንክሽን እና የፓኬጅ ጥገኝነት ዝርዝር ይፈጥራል።
- `<js>/<Group>.hix/api.js` እና `api.d.ts`፦ በግሩፕ መሠረት የሚወጡትን የፊት ገጽ `icode` ኢንኮደር/ዲኮደር እና የጥሪ መገናኛዎች ይፈጥራል።
