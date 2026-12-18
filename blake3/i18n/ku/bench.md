Li ser bingeha Apple M2 Max (ARM64 / ARMv8 NEON) û AMD Ryzen AI Max+ 395 (x86_64 / AVX-512F+BW + AVX2), berawirdkirina berhemdariya `@blake3`, `blake3`-a fermî ya Rust û [b3_tree](https://github.com/u220/b3_tree) di bin şertên têketina domdar, binaxên parçeyî (`hash_blocks`) û yekkirina girêkên dêûbav (`merge_root`) de:

![Berawirdkirina berhemdariya MoonBit blake3, Rust blake3 û b3_tree](https://x-0.kdns.fr/ilJj_1HjSSNLbRQfhG_t2M7qvvQVeTb41cpkQTyBi6Q)

- Peyamên kurt (`hash_64b` heta `hash_1k`): rêya kompreskirina raster a tomarên skaler a yek parçeyê, da ku derengiya veqetandinê û barkirina SIMD were rakirin
- Çend parçe û peyamên mezin (`hash_16k` heta `hash_4m`): armancên Native di dema xebitandinê de li gorî taybetmendiyên pêvajoyê navokên kompreskirina paralel a çend parçeyan ên ARMv8 NEON an x86 AVX2 / AVX-512 belav dikin
- `hash_blocks_4m` û `merge_root`: berhemdariya parçekirina binaxên Merkle bi mezinahiyeke sabît û yekkirina zêdeker a xulasayên kokê tê nirxandin; derketin bi standarda `b3_tree` re di asta bytean de yek e
- Armancên Wasm-GC rêya tomarên skaler dixebitînin, da ku hem veguhastina çend-platformî û hem jî yekrengiya derketinê bê parastin
