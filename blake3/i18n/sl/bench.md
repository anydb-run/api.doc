Na podlagi Apple M2 Max (ARM64 / ARMv8 NEON) in AMD Ryzen AI Max+ 395 (x86_64 / AVX-512F+BW + AVX2) primerjamo pretok `@blake3`, uradne Rustove `blake3` ter [b3_tree](https://github.com/u220/b3_tree) pri neprekinjenem vhodu, razdelitvi na poddrevesa po blokih (`hash_blocks`) in združevanju starševskih vozlišč (`merge_root`):

![Primerjava pretoka MoonBit blake3, Rust blake3 in b3_tree](https://x-0.kdns.fr/ilJj_1HjSSNLbRQfhG_t2M7qvvQVeTb41cpkQTyBi6Q)

- Kratka sporočila (od `hash_64b` do `hash_1k`): neposredno stiskanje s skalarji v registrjih za en blok, s čimer se izognemo zakasnitvam razporejanja in polnjenja SIMD
- Več blokov in velika sporočila (od `hash_16k` do `hash_4m`): Native ciljna koda med izvajanjem glede na zmogljivosti procesorja izbere vzporedno večblokovno stiskanje z ARMv8 NEON ali x86 AVX2 / AVX-512
- `hash_blocks_4m` in `merge_root`: ocenimo pretok pri razdelitvi Merkleovega poddrevesa na bloke stalne velikosti ter inkrementalnem združevanju korenskih povzetkov, izhod je bajtno enak specifikaciji `b3_tree`
- Cilj Wasm-GC izvaja pot s skalarji v registrjih, obenem pa zagotavlja prenosljivost med platformami in konsistentnost izhoda
