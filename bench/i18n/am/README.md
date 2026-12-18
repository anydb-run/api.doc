# bench

በብዙ ንኡስ ፓኬጆች የሚካፈል የአፈጻጸም ማይክሮቤንችማር ረዳት ላይብረሪ፤ አዳፕቲቭ ሚዲያን ታይመር፣ ዲተርሚኒስቲክ የሙከራ ውሂብ ቢልደር እና የJSON መለኪያ ፎርማተር ይሰጣል፤ Native፣ Wasm፣ Wasm-GC እና JS ዒላማዎችን ይደግፋል።

## የአጠቃቀም ምሳሌ

በ`moon.pkg` ውስጥ ያስገቡ፦

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

አዳፕቲቭ ሚዲያን ታይመርን በመጠቀም የሲንክሮናስ እና አሲንክሮናስ ከርነል ጊዜን ለመለካት ሲሰሩ፣ አንድ ዓይነት ስትራክቸር ያለውን መለኪያ አውጡ፦

```moonbit
// ዲተርሚኒስቲክ የእታወቅ ስሌት ስሪትን ዝግጁ አድርጎ አዳፕቲቭ ማይክሮቤንችማርን ያስኬዱ
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// በባይት የመተላለፍ ፍጥነት ፎርማት የJSON መለኪያዎችን አውጡ
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## የኢንተርፌስ ማብራሪያ

### አዳፕቲቭ ሚዲያን ታይምንግ

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`፦ በአንድ ጊዜ የማሞቂያ ወይም በጊዜ ባጀት የድግግሞሽ ብዛትን ያስተካክላል እና `(median_us, xor_sink)`ን ይመልሳል።
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`፦ የአሲንክሮናስ የሥራ ጫናን በእያንዳንዱ ዙር የሚወስደውን ሚዲያን ማይክሮሰከንድ ይለካል።

### ዲተርሚኒስቲክ ውሂብ እና JSON መለኪያዎች

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`፦ በቤንችማር ሙከራዎች መካከል ሊደገም የሚችል ሐሰተኛ የዘፈቀደ ባይት ቅደም ተከተል ይፈጥራል።
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`፦ መደበኛ የቤንችማር ውጤት JSON ኦብጀክት ይገነባል።

የምንጭ ኮዱ እና ሙከራዎች በ[bench](https://atomgit.com/anydb/api/tree/main/bench) ውስጥ ይገኛሉ።
