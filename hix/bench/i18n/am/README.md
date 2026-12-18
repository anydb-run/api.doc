# hix/bench

`hix` RPC ፍሬምወርክ ማይክሮቤንችማርክ እና ከጫፍ እስከ ጫፍ የስልጠነ አሠራር የመሞከሪያ ስብስብ፤ የመስመር ፕሮቶኮል ኢንኮዲንግና ዲኮዲንግ፣ የCookie ኢንኮዲንግ እና በአገልጋይ ላይ የተደራረቡ ጥያቄዎችን ማከፋፈልን የሚያካትት ሲሆን ከRust ተፈጥሯዊ `hix` የማጣቀሻ አፈጻጸም ጋር ይነጻጸራል።

ዋና ዋና ክፍሎችን [hix/core](https://github.com/anydb-run/api/tree/main/hix/core)፣ [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) እና [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) ውስጥ ያያሉ።

## የማስኬድ ዘዴ

በNative ወይም በWasm-GC ሥር የrelease ቤንችማርኩን አስኬዱ፦

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

የNative፣ Wasm-GC እና የRust የንጽጽር ቡድን ሙሉ ቤንችማርኮችን አስኬደው አጠቃላይ ውጤቱን ያወጡ፦

```bash
bun ./hix/bench/script/run.js
```

## የግምገማ ፕሮጀክቶች

- `frame_encode_16` / `frame_encode_into_16`፦ የተገለለ ምላሽ ፍሬሞችን በቡድን የመኮድ እና የቡፈርን እንደገና የመጠቀም ኢንኮዲንግ
- `frame_decode_16` / `frame_decode_view_16`፦ የተገለለ ምላሽ ፍሬሞችን በሙሉ የመዳከም እና ዜሮ-ኮፒ ተመልካችን በመዝዋት
- `call_li_roundtrip_8`፦ የ`CallLi` ቡድን ጥያቄዎችን `icode` በመኮድና በመዳከም እንዲሁም የመለኪያዎችን በማረጋገጥ የሚከናወን የመሄትና የመመለስ ሂደት
- `b64url_roundtrip_64`፦ የመሣሪያ Cookieን base64url በመኮድና በመዳከም የሚፈጠረው የሥራ መጠን
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`፦ አንድ የአንድ-ወደ-አንድ ጥሪ፣ ተደራራቢ የቡድን ጥሪዎች እና በአገልጋይ ላይ የሚደረግ የስትሪም ማስተላለፍን ከጫፍ እስከ ጫፍ የማስተዳደር
- `cookie_i_existing`፦ `CookieI` መካከለኛ ሶፍትዌርን በማገናኘት እና ትክክለኛ የመሣሪያ Cookieን በመያዝ የሚከናወን ሙሉ የRPC ሂደት ጊዜ
