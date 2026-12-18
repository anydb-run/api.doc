Op basis van Apple M2 Max (ARM64 / ARMv8 NEON) en AMD Ryzen AI Max+ 395 (x86_64 / AVX-512F+BW + AVX2) wordt de doorvoer vergeleken van `@blake3`, de officiële Rust `blake3` en [b3_tree](https://github.com/u220/b3_tree) bij continue invoer, subbomen in blokken (`hash_blocks`) en samenvoeging van ouderknopen (`merge_root`):

![Vergelijking van de doorvoer van MoonBit blake3, Rust blake3 en b3_tree](https://x-0.kdns.fr/ilJj_1HjSSNLbRQfhG_t2M7qvvQVeTb41cpkQTyBi6Q)

- Korte berichten (`hash_64b` tot `hash_1k`): het pad met scalaire registers comprimeert direct in één blok, waardoor vertragingen door instructiescheduling en SIMD-laden worden vermeden
- Meerdere blokken en grote berichten (`hash_16k` tot `hash_4m`): de Native-target distribueert op runtime op basis van processor-eigenschappen de parallelle compressiekernen voor meerdere blokken over ARMv8 NEON of x86 AVX2 / AVX-512
- `hash_blocks_4m` en `merge_root`: de doorvoer wordt geëvalueerd bij het verdelen van Merkle-subbomen in vaste groottes en het incrementeel samenvoegen van root-hashes; de uitvoer blijft byte-identiek aan de specificatie van `b3_tree`
- De Wasm-GC-target voert het pad met scalaire registers uit, waarbij zowel cross-platform portabiliteit als consistente uitvoer worden gewaarborgd
