# http/bench/tcp

HTTP/1.1 የሎፕባክ TCP ሰርቨር የታንሰስ ማነጻጸሪያ ቤንችማርክ፣ በተመሳሳይ የሎካል ሎፕባክ የተመሳሳይ-ጊዜ ጫና ሙከራ ውስጥ የራስ-ገንባ [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) እና መደበኛውን `moonbitlang/core/async/http` የሰርቨር አፈጻጸም ያነጻጽራል።

የሜሞሪ ደረጃ ማይክሮ-ቤንችማርክን [http/bench](https://github.com/anydb-run/api/tree/main/http/bench) ይመልከቱ።

## የማስኬድ ዘዴ

ይህ ቤንችማርክ Native ግብን ብቻ ይደግፋል፤ በቀጥታ ሊሠራ ወይም በአጠቃላይ ስክሪፕት አማካይነት የታንሰስ ማነጻጸሪያውን ውጤት ሊያሳይ ይችላል፦

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## የግምገማ ፕሮጀክቶች

- `tcp_get_c1_300`፦ በአንድ ቀጣይ ግንኙነት በተከታታይ `GET /health` መጠየቅ
- `tcp_get_c16_1600`፦ በብዙ የተመሳሳይ-ጊዜ ቀጣይ ግንኙነቶች `GET /health` መጠየቅ
- `tcp_put128_c16_1600`፦ በብዙ የተመሳሳይ-ጊዜ ቀጣይ ግንኙነቶች 128 ባይት ጭነት ያለውን `PUT /echo` የመመለሻ ጥያቄ መላክ
