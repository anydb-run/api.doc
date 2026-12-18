# demo/db

`native`፣ `wasm` እና `wasm-gc` ግብያትን የሚሸፈኝ የዳታቤዝ እና የካሽ ምርመራ ማላምት ላይብረሪ፤ በኮማንድ ላይን አካባቢያዊ አገልጋይ እና በዳር ፋንክሽን መግቢያዎች መካከል ያለውን የሚደጋገም የማያያዝ ኮድ ለማስወገድ ያገለግላል።

የ PostgreSQL እና Valkey የተጋጣሚ ማያያዝ እና ምርመራ አፈጻጸቶችን በ [demo/app/api/probe](https://atomgit.com/anydb/api/tree/main/demo/app/api/probe) ውስጥ ይመዝግባል፤ ዋናውን የንግድ ፓኬጅ ዜሮ የዳታቤዝ ደንበኛ ጥገኝነት እንዲኖረው ያደርጋል።

## አጠቃቀም እና መገናኛዎች

በአስተናጋጅ መግቢያ ፓኬጅ `moon.pkg` ውስጥ ከተካተተ በኋላ፣ በአገልጋይ መነሻ ምዕራፍ ውስጥ አንድ ጊዜ መመዝገብ ብቻ ይበቃል፦

```moonbit
// በአገልጋይ መነሻ ጊዜ የዳታቤዝ እና የካሽ ምርመራ ሆክዎችን ይመዝገቡ
@demo_db.register()

// የማያያዝ ሕረትን በቀጥታ ማስገባትም ይቻላል (በኮማ የተለዩ ብዙ የተጋጣሚ ኖዶች አድራሻዎችን ይደግፋል) ምርመራውን ለማከናወን
let pg_status = @demo_db.probe_pg("postgres://demo:pass@10.0.0.1:5432/demo,postgres://demo:pass@10.0.0.2:5432/demo")
let vk_status = @demo_db.probe_vk("valkey://10.0.0.1:6379/0,valkey://10.0.0.2:6379/0")
```

የመገናኛው የመመለሻ ዋጋ ስምምነት እንደሚከተለው ነው፦

- እታዎቹ ባዶ ከሆኑ ወይም ሁሉም ነጥቦች ባዶ ከሆኑ `"skipped"` ይመለሳል

- ሁሉንም የተጋጣሚ ኖዶች በቅደም ተከተል በመተንተን `@pg.PeerClient::connect` (የ `SELECT version()`ን ያስፈጽማል) ወይም `@vk.PeerClient::connect` (የ `@vk.ping`ን ያስፈጽማል) ይጠራል፤ የመጀመሪያው ኖድ ሊደረስ ሲያቅት በራሱ ወደ ቀጣዩ ኖድ ይተላለፋል

- ምርመራው ሲሳካ `"ok: <በአገልጋይ የተመለሰው ጽሑፍ>"` ይመለሳል፤ ሲከሸፍ ደግሞ `"err: <የስህተት መልእክት>"` ይመለሳል

ተጨማሪ የማያያዝ መለኪያዎች (እንደ TLS፣ የጊዜ ገደብ እና ማረጋገጫ) ከ [pg](https://atomgit.com/anydb/api/tree/main/pg) እና [vk](https://atomgit.com/anydb/api/tree/main/vk) የ URI ትንታኞች ይወሰዳሉ።
