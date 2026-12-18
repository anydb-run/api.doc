Basert på Apple M2 Max (ARM64 / ARMv8 NEON) og AMD Ryzen AI Max+ 395 (x86_64 / AVX-512F+BW + AVX2) sammenlignes gjennomstrømning for `@blake3` med offisiell Rust `blake3` og [b3_tree](https://github.com/u220/b3_tree) under kontinuerlig inndata, delte deltrær (`hash_blocks`) og sammenslåing av foreldrenoder (`merge_root`):

![Sammenligning av gjennomstrømning mellom MoonBit blake3, Rust blake3 og b3_tree](https://x-0.kdns.fr/ilJj_1HjSSNLbRQfhG_t2M7qvvQVeTb41cpkQTyBi6Q)

- Korte meldinger (fra `hash_64b` til `hash_1k`): Enkeltblokkveien med skalare registre komprimeres direkte for å unngå forsinkelser fra instruksjonsfordeling og SIMD-lading
- Fleire blokker og store meldinger (fra `hash_16k` til `hash_4m`): Native-målet distribuerer ved kjøring parallele komprimeringskjerner for flere blokker (ARMv8 NEON eller x86 AVX2 / AVX-512) basert på prosessorens egenskaper
- `hash_blocks_4m` og `merge_root`: Vurdering av gjennomstrømning ved å dele inn Merkle-deltrær i faste størrelser og inkrementelt sammenslåing av rot-hasj. Utdataene er byte-for-byte identiske med `b3_tree`-spesifikasjonen
- Wasm-GC-målet kjører skalare registreveier og ivaretar samtidig plattformuavhengig portabilitet og konsistente utdata
