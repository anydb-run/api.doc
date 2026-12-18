Med utgångspunkt i Apple M2 Max (ARM64 / ARMv8 NEON) och AMD Ryzen AI Max+ 395 (x86_64 / AVX-512F+BW + AVX2), jämförs genomströmningen för `@blake3`, den officiella Rust-implementeringen av `blake3` samt [b3_tree](https://github.com/u220/b3_tree) vid kontinuerlig inmatning, delade blockträd (`hash_blocks`) och sammanfogning av föräldranoder (`merge_root`):

![Jämförelse av genomströmning mellan MoonBit blake3, Rust blake3 och b3_tree](https://x-0.kdns.fr/ilJj_1HjSSNLbRQfhG_t2M7qvvQVeTb41cpkQTyBi6Q)

- Korta meddelanden (`hash_64b` till `hash_1k`): Kompresion via skalär registerväg med ett block undviker schemaläggnings- och SIMD-laddningsfördröjningar
- Flera block och stora meddelanden (`hash_16k` till `hash_4m`): Nativmålet distribuerar vid körning parallella flersblockskompressionskärnor med ARMv8 NEON eller x86 AVX2 / AVX-512, beroende på processorns egenskaper
- `hash_blocks_4m` och `merge_root`: Utvärderar genomströmningen vid uppdelning av Merkle-träd i block med fast storlek samt inkrementell sammanfogning av rotdigestar; utdatan är byteexakt identisk med `b3_tree`-specifikationen
- Wasm-GC-målet kör skalära registervägar och balanserar plattformsoberoende portabilitet med utdatakonsistens
