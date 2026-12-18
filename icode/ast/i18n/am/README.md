# icode/ast

`anydb/icode` የስንጠታ ትንተና እና የኮድ ማመንጫ ዋና ላይብረሪ ሲሆን፣ `icode-gen` እና የተለዩ የኮድ ማመንጫ መሣሪያዎች እንዲጠቀሙበት ይሰጣል።

## ዋና መገናኛዎች

- `generate(source, icode_alias?)`፦ በመበቆል ኮድ ስትሪንግ ውስጥ ያሉትን `#icode.*` መዋቅሮችና ኢንሙሬሽኖች ትንትኖ፣ የተመረተውን የMoonBit መበቆል ኮድ ይመልሳል፤ መበቆል ኮዱ `#icode.*` ምልክት ካልያዘ `None` ይመልሳል፣ የስንጠታ ወይም የባህሪ ስህተት ሲያጋጥም ደግሞ `GenError` ይገልባጣል
- `GENERATED_HEADER`፦ በተመረተው ፋይል የመጀመሪያ መስመር መለኪያ ቋሚ (`// በicode-gen የተመረተ። አትጻረኙ።\n`)
- `GenError`፦ የኮድ ማመንጫ ስህተት ኢንሙሬሽን (`ParseFailed`፣ `InvalidAttr`፣ `UnsupportedType`)
