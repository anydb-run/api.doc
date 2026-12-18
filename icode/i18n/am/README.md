# anydb/icode

ለ Native (LLVM) እና Wasm-GC ሁለቱንም ዒላማዎች የሚያገለግል የMoonBit ኮሎም-ቤዝድ ባይነሪ ሴሪያላይዜሽንና ዲሴሪያላይዜሽን ላይብረሪ፤ ከRust ስሪት `icode` እና ከJS ስሪት `@i18n.site/icode` ጋር በlittle-endian ስርዓት ፕሮቶኮል በባይት ደረጃ የሚገናኝ ነው።

ተመሳሳይ ፊልዶችን በኮሎም አድርጎ ዳግም ያደራጃል፤ የቢት ኮምፕሬሽን፣ PFOR ለውጥ ማስተካከያ፣ የስትሪንግ ክፍል-ክፍል ዲክሽነሪ እና v128 SIMD / ስካላር ቻናሎችን በማዋሃድ ከፍተኛ ታፕ እና ዝቅተኛ የኮድ መጠንን በአንድ ጊዜ ያሟላል።

## ማስገባት እና አደራደር

በፕሮጀክቱ ውስጥ የሩንታይም ጥገኝነቶችን ጨምሮ የኮድ ማመንጫ ኮማንድ-ላይን መሣሪያውን ያስገቡ፦

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

በማሰራጨትና በመለቀቅ የሚያስፈልጉ ፓኬጅ ዳይሬክቶሪዎች ውስጥ `moon.pkg`ን አዘጋጅ (የMoonBit ውጫዊ መሣሪያ ባህሪያት የስም ኔምስፔስ `#icode.*`ን ይጠቀማል፤ ኮምፓይለሩ ዜሮ ማስጠንቀቂያ ይሰጣል፣ ማንኛውንም ማስጠንቀቂያ መዝጋት አያስፈልግም)፦

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## ፈጣን ማስጀመር

በስትራክቸር ወይም በኢንሁመሽን ላይ `#icode._`ን አስገድድ (ወይም `#icode.encode` / `#icode.decode`ን በተናጠል አስገድድ)፦

```moonbit
#icode._
pub enum Kind {
  Sensor
  Gateway
}

#icode._
pub struct Metric {
  id : UInt
  kind : Kind
  label : String
  value : Float
}
```

`icode-gen`ን በመሥራት በተመሳሳይ ዳይሬክቶሪ ውስጥ `*.icode.mbt` የኮድ ማስተላለፊያና የመልሶ ማግኛ ኮድ ያመነጩ (በCI ማረጋገጫ ሁነታ `icode-gen --check`ን ይጠቀሙ)፦

```bash
icode-gen
icode-gen --check
```

በቢዝነስ ኮዱ ውስጥ በቀጥታ ሴሪያላይዝ ወይም ዲሴሪያላይዝ ያድርጉ፦

```moonbit
// በቀጥታ ማስተላለፍና ማግኘት
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// የማስተላለፊያ ቡፈርን በመልቀቅ የሜሞሪ አሰጣጥን መቀነስ
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// የማግኘት ርዝመትን በራስ-ሰር መገደብ (ለጎነጹ የተበላሹ ግብዓቶችን ለመከላከል)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## የሞዱል አወቃቀር

- `anydb/icode/lib`፦ ዋናው ኮሎም-ቤዝድ ባይነሪ ሩንታይም (`Encode`፣ `Decode`፣ `Out`፣ `IcodeError`፣ SIMD እና ስካላር ኮምፕሬሽን ዲኮደሮች)
- `anydb/icode/ast`፡ በ`moonbitlang/parser` ላይ የተመሠረተ የ`#icode.*` ሲንታክስ ምተንታኝና የኮድ ምፍጫ ላይብረሪ
- `anydb/icode/icode-gen`፦ የራሱን የሚሠራ የኮድ ማመንጫ መሣሪያ `icode-gen`፤ የምንጭ ኮዱን በመመርመር `*.icode.mbt` ያመነጫል

## የአፈጻጸም ግምገማ

`log`፣ `mesh`፣ `minecraft_savedata` እና `mk48` የተባሉ አራት መደበኛ ሙከራዎችን በመጠቀም፣ በNative (Apple M2 Max) እና Wasm-GC (moonrun release) ሁነታዎች ለመደበኛው `moonbitlang/protobuf` እና `@json` ጋር ይነጻጸራል፦

- ከ`moonbitlang/protobuf` ጋር ሲነጻጸር፦ በሁለቱም ዒላማዎች ላይ የማሰራጨት ጂኦሜትሪካዊ አማካይ throughput 16.5x ጨምሯል (Native 31.0x፣ Wasm-GC 8.8x)፤ የመለቀቅ throughput 10.8x ጨምሯል (Native 8.9x፣ Wasm-GC 13.0x)፤ የመነሻ መጠንም 57.5% ቀንሷል
- ከ`core/json` ጋር ሲነጻጸር፦ በሁለቱም ዒላማዎች ላይ የማሰራጨት ጂኦሜትሪካዊ አማካይ throughput 23.6x ጨምሯል (Native 33.1x፣ Wasm-GC 16.8x)፤ የመለቀቅ throughput 28.8x ጨምሯል (Native 26.7x፣ Wasm-GC 31.1x)፤ የመነሻ መጠንም 87.6% ቀንሷል

![የMoonBit ማሰራጨትና መለቀቅ throughput ንጽጽር (Native እና Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![የMoonBit የኮድ መጠን ማነጻጸሪያ (icode፣ moonbitlang/protobuf፣ JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
