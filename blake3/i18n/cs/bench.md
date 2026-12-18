Na základě Apple M2 Max (ARM64 / ARMv8 NEON) a AMD Ryzen AI Max+ 395 (x86_64 / AVX-512F+BW + AVX2) porovnejte propustnost `@blake3`, oficiálního Rustu `blake3` a [b3_tree](https://github.com/u220/b3_tree) při souvislém vstupu, rozdělování do podstromů (`hash_blocks`) a slučování rodičovských uzlů (`merge_root`):

![Porovnání propustnosti MoonBit blake3, Rust blake3 a b3_tree](https://x-0.kdns.fr/ilJj_1HjSSNLbRQfhG_t2M7qvvQVeTb41cpkQTyBi6Q)

- Krátké zprávy (`hash_64b` až `hash_1k`): přímá komprese pomocí skalárních registrů v jedné blokové cestě, která eliminuje zpoždění plánování a načítání SIMD
- Více bloků a velké zprávy (`hash_16k` až `hash_4m`): nativní cíl během běhu podle vlastností procesoru rozděluje práci mezi paralelní kompresní jádra pro ARMv8 NEON nebo x86 AVX2 / AVX-512
- `hash_blocks_4m` a `merge_root`: vyhodnoťte propustnost při rozdělování Merkleova stromu na bloky pevné velikosti a inkrementálním slučování kořenových souhrnů; výstup musí být po bytech shodný se specifikací `b3_tree`
- Cíl Wasm-GC používá skalární registrační cestu, čímž zajišťuje přenositelnost napříč platformami i konzistentnost výstupu
