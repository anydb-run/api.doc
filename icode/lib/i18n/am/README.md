# icode/lib

የMoonBit ኮሉማር ባይነሪ ሴሪያላይዜሽንና ዲሴሪያላይዜሽን ዋና ላይብረሪ፣ ለNative (LLVM) እና Wasm-GC ሁለት ዒላማዎች የተዘጋጀ ነው።

ተመሳሳይ ፊልዶች በኮሉም መሰረት እንደገና ይደራጃሉ እና ይጭመቃሉ፤ ትንሽ መጠንንና ከፍተኛ የመረጃ ፍሰትን በአንድ ጊዜ ያሟላል፣ እንዲሁም ከRust ስሪት `icode` ጋር ትንሽ-ኤንዲያን ላይን ፕሮቶኮልን ይስማማል።

## የአፈጻጸም ግምገማ

${ ./bench.md }

## የመጫንታና የመጠቀም ምሳሌ

የመፈለጊያዎችንና የኮድ ፈጣሪ መሣሪያውን ይጫኑ፦

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

በ `moon.pkg` ውስጥ የሥራ ጊዜ ማህበቅን ያስገቡ (`#icode.*` የMoonBit ውጫዊ መሣሪያ ባህሪያት የስም ክልል ስለሆነ፣ ዜሮ የኮምፓይለር ማስጠንቀቂያ)፦

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

በመዋቅር ወይም በዝርዝር ላይ `#icode._` ምልክት ይጨምሩ፣ `icode-gen`ን በመሥራት `*.icode.mbt` የመጻጫና የመቀየር ኮድን ከፈጠሩ በኋላ በቀጥታ ይጠቀሙበት፦

```moonbit
// በቀጥታ ኢንኮዲንግ እና ዲኮዲንግ
let raw = @icode.encode(value)
let restored : MyType = @icode.decode(raw)

// የሜሞሪ አሰጣጥን ለመቀነስ የውጤት ቡፈርን እንደገና ይጠቀሙ
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// የተዘጋጀ የዲኮዲንግ ርዝመት ገደብ (ለጎጂ የተዛቡ ግብዓቶችን ለመከላከል)
let checked : MyType = @icode.decode_with_limit(bytes, 1048576)
```

## ዋና ኢንተርፌሶች

- `encode`፦ `Encode`ን የገለጸ አንድን እሴት ወደ ወሳኝ ትንሽ-ኤንዲያን ባይት ፍሰት ይሴሪያላይዝ ያደርጋል
- `encode_with_out`፦ ለሴሪያላይዜሽን `Out` ቡፈርን እንደገና ይጠቀማል
- `decode`፦ የነባሪውን ገደብ በመጠቀም `Decode`ን የገለጸ አንድን እሴት ይዲኮድ ያደርጋል፤ ሲከሸፍ `IcodeError`ን ያስነሳል
- `decode_with_limit`፦ የተዘጋጀ የኮሉም ርዝመት ገደብ በመጠቀም ይዲኮድ ያደርጋል
- `Out::new` / `Out::clear`፦ እንደገና ሊጠቀሙ የሚችሉ የኢንኮዲንግ ቡፈሮችን ይፈጥራሉ እና ይጠራጭሉ
- `IcodeError`፦ የዲኮዲንግ ስህተት ኢንሁመራን (ከገደብ ውጭ መድረስ፣ የተዛባ ኢንኮዲንግ፣ የUTF-8 ማረጋገጫ መሳይ፣ የተደጋጋሚ ቁልፍ ወዘተን ያካትታል)
