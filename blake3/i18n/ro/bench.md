Pe baza Apple M2 Max (ARM64 / ARMv8 NEON) și AMD Ryzen AI Max+ 395 (x86_64 / AVX-512F+BW + AVX2), se compară debitul `@blake3` cu cel al `blake3` oficial din Rust și al [b3_tree](https://github.com/u220/b3_tree) în condiții de intrare continuă, subarbori fragmentați (`hash_blocks`) și fuziunea nodurilor părinte (`merge_root`):

![Comparația debitului între MoonBit blake3, Rust blake3 și b3_tree](https://x-0.kdns.fr/ilJj_1HjSSNLbRQfhG_t2M7qvvQVeTb41cpkQTyBi6Q)

- Mesaje scurte (de la `hash_64b` la `hash_1k`): calea scalară a registrelor comprimă direct blocul unic, evitând latențele de planificare și de încărcare SIMD
- Blocuri multiple și mesaje mari (de la `hash_16k` la `hash_4m`): ținta nativă distribuie la rulare, în funcție de caracteristicile procesorului, nucleele de compresie paralelă pe blocuri multiple ARMv8 NEON sau x86 AVX2 / AVX-512
- `hash_blocks_4m` și `merge_root`: se evaluează debitul la divizarea subarborilor Merkle pe dimensiuni fixe și la fuziunea incrementală a rezumatelor rădăcinii, ieșirea rămânând identică pe octeți cu specificația `b3_tree`
- Ținta Wasm-GC execută calea scalară a registrelor, echilibrând portabilitatea multiplatformă cu consistența ieșirii
