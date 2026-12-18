በ Apple M2 Max（ARM64 / ARMv8 NEON）ና AMD Ryzen AI Max+ 395（x86_64 / AVX-512F+BW + AVX2） ላይ፣ `@blake3`ን ከሚገልጽ Rust `blake3` እና ከ [b3_tree](https://github.com/u220/b3_tree) ጋር በቀጣይ ኢንፑት፣ በክፍል ንዑስ ዛፍ（`hash_blocks`） እና በወላጅ ኖድ ማዋሃድ（`merge_root`） ሁኔታዎች ውስጥ ያለውን ምርት አቅም አነጻጽሯል፦

![የMoonBit blake3፣ Rust blake3 እና b3_tree የምርት አቅም ንጽጽር](https://x-0.kdns.fr/ilJj_1HjSSNLbRQfhG_t2M7qvvQVeTb41cpkQTyBi6Q)

- አጭር መልእክቶች（`hash_64b` እስከ `hash_1k`）፦ የአንድ ክፍል ስካላር ሪጂስተር መንገድ በቀጥታ ይጫናል፤ የስክዙሊንግ እና የSIMD ጭነት መዘግየትን ይቀላጥቃል
- ብዙ ክፍሎች እና ትልልቅ መልእክቶች（`hash_16k` እስከ `hash_4m`）፦ የNative ግብ በሥራ ጊዜ በፕሮሰሰሩ ባህሪያት መሠረት የARMv8 NEON ወይም x86 AVX2 / AVX-512 ብዙ-ክፍል ትይዩ ማጫን ኤርኒሎችን ይመርጣል
- `hash_blocks_4m` እና `merge_root`፦ በተወሰነ መጠን የተከፈሉ የMerkle ንዑስ ዛፎችን እና በደረጃ የሚገባ የራይዝ ማጠቃለያን በምርት አቅም ይገምታል፤ ውጤቱም ከ`b3_tree` ስፔሲፊኬሽን ጋር በባይት ደረጃ ይጣጣማል
- የWasm-GC ግብ ስካላር ሪጂስተር መንገድን ያስከዳል፤ በተለያዩ መድረኮች ላይ የመተላለፍ አቅምንና የውጤት ተመሳሳይነትን አንጻ ይጠብቃል
