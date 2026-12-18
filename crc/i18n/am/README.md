# crc

በሙሉ በMoonBit የተጻፈ የዙር ተዛማጅ ማረጋገጫ ላይብረሪ ሲሆን፣ Native፣ Wasm-GC፣ Wasm እና JS ዒላማዎችን ይግጥማል።

በጅህዴክ የተገባ CRC16-XMODEM፣ CRC16-CCITT-FALSE፣ እንዲሁም በተዛማጅ የሰንጠረዥ ፍለጋ ማሻሻል ያዘ CRC32 እና CRC32Cን ያካትታል፤ የጨምሮ ፍሰት አስላጊዎችን እና የGF(2) ማትሪክስ ማዋሃድ መገናኛዎችን ይሰጣል።

## የአጠቃቀም ምሳሌዎች

በ`moon.pkg` ውስጥ ያስገቡ፦

```moonbit
import {
  "anydb/api/crc",
}
```

አንድ ጊዜ ወይም በክፍሎች በጨምሮ አስላጭ አስሎ የማረጋገጫ ውጤቶችን ውህድ፦

```moonbit
// CRC16-XMODEM፣ CRC32 እና CRC32Cን አንድ ጊዜ አስላ
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// በክፍሎች በጨምሮ ካስላ በኋላ እንደገና ለመጠቀም አስወግድ
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// ዋናውን ውሂብ ሳይፈልግ የሁለት የውሂብ ክፍሎችን የማረጋገጫ ውጤቶችን ውህድ
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## አልጎሪዝሞች እና ባህሪያት

- ሁሉም መገናኛዎች `BytesView`ን ይቀበላሉ፤ በክፍል ማንበብ ኮፒ ማድረግ አያስፈልግም
- CRC32 እና CRC32C የክፍል ሰንጠረዥ ፍለጋ ዋና ዙር ይጠቀማሉ፤ በእያንዳንዱ ዙር ብዙ ባይቶችን በአንድ ጊዜ በማስተላለፍ ለትላልቅ የውሂብ ቦታዎች ፍጥነትን ያሳድጋሉ
- `crc32_combine` እና `crc32c_combine` በGF(2) ማትሪክስ ፈጣን ኃይል ላይ የተመሠረቱ ሲሆን፣ በሎጋሪዝማዊ ጊዜ የክፍል የማረጋገጫ ውጤቶችን ይዋሃዳሉ

## የመገናኛዎች ማብራሪያ

### 16-ቢት ማረጋገጫ

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)`፦ የባይት ክፍል ወይም የሁሉንም ASCII ጽሑፍ CRC16-XMODEMን አንድ ጊዜ ያስላል (መነሻ እሴቱ ሙሉ በሙሉ ዜሮ ነው፤ ለክላስተር ስሎት ሃሽ ምቹ ነው)
- `crc16_ccitt(data)`፦ CRC16-CCITT-FALSEን አንድ ጊዜ ያስላል
- `Crc16::xmodem()` / `Crc16::ccitt()`፦ የጨምሮ አስላጊን ይፈጥራል፤ ከ`update(chunk)`፣ `finalize()` እና `reset()` ጋር ይጠቀማል

### 32-ቢት ማረጋገጫ

- `crc32(data)` / `crc32c(data)`፦ የIEEE 802.3 እና የCastagnoli ማረጋገጫዎችን አንድ ጊዜ ያስላሉ
- `Crc32::ieee()` / `Crc32::castagnoli()`፦ የጨምሮ አስላጊን ይፈጥራል፤ ከ`update(chunk)`፣ `finalize()` እና `reset()` ጋር ይጠቀማል
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)`፦ የሚያገናኙ ሁለት የክፍል ማረጋገጫዎችን ወደ የተጣበቀው ውሂብ ማረጋገጫ ይዋሃዳሉ

ምንጭ ኮድ እና ሙከራዎችን በ[crc](https://github.com/anydb-run/api/tree/main/crc) ይታዩ።
