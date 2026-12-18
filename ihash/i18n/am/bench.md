በ Apple M2 Max（ARM64 / ARMv8 Crypto） እና AMD Ryzen AI Max+ 395（x86_64 / AVX-512 VAES + AES-NI） ላይ፣ `@ihash`፣ Rust [ihash](https://github.com/u220/ihash) እና የ MoonBit መደበኛ ላይብረሪ `@builtin.Hasher` በተለያዩ መጠኖች መልእክቶች እና CTR የቁልፍ ፍሰት ማሞያ ሁኔታዎች ውስጥ የሚያሳዩትን የፍሰት ፍጥነት ማነጻጸር፦

![የ MoonBit ihash፣ Rust ihash እና መደበኛ ላይብረሪ የፍሰት ፍጥነት ማነጻጸር](https://x-0.kdns.fr/I4uIvO08D4440cXCjesy9TgTYmlk9KQHWB1oMiPtF6g)

- የአጭር መልእክት ክልል（`hash_16b` እስከ `hash_256b`）፦ የጥሪ ስምምነትን፣ የስታክ ፍሬም ዝግጅትን እና በአንድ ዙር የ AES ማጠቃለያን በማጠቃለል የሚፈጠረውን ቋሚ ወጪ በዋናነት መለካት
- የመካከለኛ እና ትላልቅ መልእክት ክልል（`hash_1k` እስከ `hash_1m`）፦ Native ግቦች በባለብዙ ቻናል የሃርድዌር ትእዛዝ ፓይፕላይን በተመሳሳይ ጊዜ የግብዓት ብሎኮችን በማጠቃለል፣ የሜሞሪ መዳረሻ እና የዲኮዲንግ ባንድዊዝዝ ገደብን ሙሉ በሙሉ መጠቀም
- `stream_1m`፦ `Stream::fill` በሃርድዌር ትእዛዞች የ AES-CTR የቁልፍ ፍሰትን በቡድን በመፍጠር የሚያሳየውን የውጤት ፍጥነት መገምገም
- Wasm-GC ግቦች ዜሮ ሄፕ አልኮፌሽን T-Table AES እገዛን በመሥራት፣ ከ Native እና ከ Rust የማጣቀሻ እገዛዎች ጋር በቢት ደረጃ ሙሉ በሙሉ እንዲመሳሰል ያረጋግጣሉ
