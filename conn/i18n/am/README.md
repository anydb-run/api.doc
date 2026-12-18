# conn

በPostgreSQL እና Valkey መካከል የሚካፈል የመሠረታዊ ግንኙነት ኢንጅን፣ ሙሉ-ድርብ ማይክሮ-ባች ማዋሃድ Leader-Follower ፓይፕላይን፣ በቁልፍ የሚነሳ የብቻዊ መገናኛ ካሽ ፑል እና በሲግናል የሚገደብ የግንኙነት ፑል ይሰጣል።

ሙሉ-ድርብ ሶኬት ማንበብና ማጻፍ፣ አሲንክሮኒስ የጽሑፍ ማዋሃድ፣ `@rt.pause()` በተጠቀመ የባች ማጽዳት፣ Leader-Follower ምላሽ ዲኮዲንግና ስርጭት፣ በተመሳሳይ ጊዜ የሚከናወን ማሰረትና ማራረፍ፣ እንዲሁም የብቸኝነት ትራንዚክሽን መቆጣጠሪያን በአንድ ፓኬጅ ውስጥ ያዋህዳል፤ ይህም የላይኛው የፕሮቶኮል ክላይንት ለፍሬም ትንታኔና ለሴማንቲክስ ንብረት ላይ ብቻ እንዲያተኩር ያስችላል። የመሠረቱ ስላይዲንግ ስትሪም የማንበቢያ ቅርጫት `ReadBuf` በ[buf](https://github.com/anydb-run/api/tree/main/buf) ውስጥ ይገኛል።

## የአጠቃቀም ምሳሌ

በ`moon.pkg` ውስጥ ያስገቡ፦

```moonbit
import {
  "anydb/api/conn",
}
```

በትራንስፖርት ሽግግርና በፕሮቶኮል ኢንኮድ/ዲኮድ አዳፕተር ላይ የተመሠረተ ለስላሳ ሙሉ-ድርብ ፓይፕላይን ይገንቡ፣ ከዚያም በግንኙነት ፑል ውስጥ በኖድ አድራሻ መሠረት ግንኙነቶችን እንደገና ይጠቀሙ፦

```moonbit
// Codecን በመጠቀም የጥያቄና የምላሽ ፍሬም ስትሪም ፕሮቶኮሎችን ያስተካክሉ
let pipe = @conn.Pipeline(
  transport,
  codec,
  closed_error=() => ClosedErr,
  map_net_error=err => TransportErr(err.message()),
)

// ሙሉ-ድርብ በተመሳሳይ ጊዜ ይስራል፤ በውስጥም አጠገብ ያሉ የጥያቄ ጽሑፎችን በማይክሮ-ባች ለራስ-ራስ የሚያዋህድ አውቶማቲክ ማዋሃድ ያከናወናል
let reply = pipe.execute(wire_bytes, req)

// በአድራሻ መሠረት ግንኙነቶችን ያካሽ፣ በተመሳሳይ ጊዜ የሚፈጠሩ የመጀመሪያ ግንኙነቶች በብቻዊ ሁኔታ በራስ-ራስ ይዋሃዳሉ
let pool = @conn.Pool(
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  closed_error=() => ClosedErr,
)
let client = pool.acquire("127.0.0.1:6379", () => connect_node())
```

## ንድፍና አፈጻጸም

- ማይክሮ-ባች ጽሑፍ ማዋሃድ፦ በጽሑፍ ምትኬ መቆጣጠሪያ ውስጥ በመጀመሪያ ለመላክ የሚጠብቁ ፍሬሞችን ያካሽ፣ ከዚያም `@rt.pause()`ን በመጠቀም የአሁኑን ማይክሮ ተግባር ሰርጭት ጊዜ ይለቅ፤ በተመሳሳይ ዙር በተመሳሳይ ጊዜ ለተላኩ ኮሮች የተላኩ መልእክቶችን በአንድ ጊዜ ለመጻፍ ያዋህዳል። ይህ በ`WRITE_COALESCE_LIMIT` የተወሰነ ገደብ ሥር ሲሆን፣ የስርዓት ጥሪዎችንና ከኤጅ ሩንታይም ጋር የሚኖር የመሄድና መመለስ መስተጋብርን ይቀንሳል።
- Leader-Follower ማንበቢያ ማጠናቀቅ፦ በአንድ ጊዜ አንድ መሪ ኮር ብቻ የትራንስፖርት ስትሪሙን ያነባል፤ ከዚያም መልእክቶቹን በቅደም ተከተል ለቀዳሚው ጥያቄ ይላካል ወይም የተሰረዙ ጥያቄዎችን ያራርፋል። ማጠናቀቁን ወይም መውጣቱን ከጨረሰ በኋላ ቀጣዩን ጠብቆ ያሉትን ያነቃል፤ ይህም በማንበቢያዎች መካከል የሚከሰት የመወዳደር ግጭትና የፓይፕላይን መዛባትን ይከላከላል።
- የብቸኝነት ትራንዚክሽን መቆጣጠሪያ፦ `with_exclusive` ትራንዚክሽኑ ወይም የባች ክዋኔው እስኪጠናቀቅ ድረስ ቀጣዮቹን መደበኛ በተመሳሳይ ጊዜ የሚከናወኑ ጥያቄዎችን ይከለክላል፤ ሌሎች ኮሮች የሚጽፉት ዘመቻ ወደ ትራንዚክሽን ስትሪሙ እንዳይቀላቀል ይከላከላል።

## የኢንተርፌስ ማብራሪያ

### የፕሮቶኮል አዳፕተርና ሙሉ-ድርብ ፓይፕላይን

- `Codec[Req, Resp]` እና `StepResult[Resp]`፦ `feed`፣ `step` እና `on_fatal`ን በመጠቀም የተከፋፈለ የባይነሪ ግብዓትን ከጥያቄ ማጠናቀቅ መወሰን ለይቶ ይይዛሉ፤ `StepResult` ደግሞ `NeedMore`፣ `Done(Resp)` እና `Failed(Error)`ን ያካትታል።
- `Pipeline(transport, codec, closed_error~, map_net_error~, coalesce_limit?)`፦ ሙሉ-ድርብ የግንኙነት ፓይፕላይን ይፈጥራል።
- `execute(wire, req, timeout_ms?, bypass_tx_gate?)` / `execute_with(encode_into, req, timeout_ms?, bypass_tx_gate?, on_flushed?)`፦ የባይት ስሊሶችን ይላካሉ ወይም በቀጥታ ወደ የጋራ `@buf.ByteBuf` ይጻፉ፣ ከዚያም ምላሹን ይጠብቃሉ።
- `with_exclusive(f)` / `pump_once()` / `wait_tx_idle(timeout_ms?)`፦ የብቸኝነት ትራንዚክሽን መቆጣጠሪያን፣ በአንድ ምት ፍሬሞችን ማስገባትን፣ እንዲሁም የጽሑፍ ተራው እስኪታረቅ ድረስ መጠበቅን ያከናውናሉ።
- `auto_pipeline_enabled()` / `flush_count()` / `inflight_length()` / `is_idle()` / `is_closed()` / `fail_all(err)` / `transport()`፦ የፓይፕላይን ሁኔታን የሚፈትሹና የስህተት ማጠናቀቅን የሚያከናወኑ ሜቶዶች ናቸው።

### የግንኙነት ፑልና የስህተት ምደባ

- `Pool(is_closed~, close_conn~, closed_error~)`፦ በቁልፍ የሚነሳና እንደገና የሚጠቀም የግንኙነት ፑል ሲሆን፣ `acquire(key, open)`፣ `get_if_live(key)`፣ `invalidate(key)`፣ `close_all()`፣ `is_closed()` እና `length()`ን ይሰጣል።
- `BoundedPool(max_size?, acquire_timeout_ms?, open~, is_healthy~, close_conn~, closed_error~, timeout_error?)`፦ በሲግናል ላይ የተመሠረተ፣ የተወሰነ መጠን ያለውና ግንኙነቶችን የሚያልቅና የሚመልስ ፑል ሲሆን፣ ጤናማነትን በመመለከት የመመለስን፣ `with_conn(f)`፣ `idle_count()`፣ `total_count()`፣ `is_closed()` እና `close()` ይደግፋል።
- `classify_error(err)` እና `ErrKind`（`Closed`፣ `Timeout`፣ `Transport(String)`፣ `Other`）፦ የመሠረቱን ስህተቶች ወደ አንድ ዓይነት የስህተት ምደባ ያደራጃሉ።

የምንጭ ኮዱና ሙከራዎች በ[conn](https://github.com/anydb-run/api/tree/main/conn) ውስጥ ይገኛሉ።
