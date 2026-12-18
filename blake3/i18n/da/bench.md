Baseret på Apple M2 Max (ARM64 / ARMv8 NEON) og AMD Ryzen AI Max+ 395 (x86_64 / AVX-512F+BW + AVX2) sammenlignes gennemstrømningen for `@blake3` med den officielle Rust `blake3` og [b3_tree](https://github.com/u220/b3_tree) ved kontinuerlig input, blokundertræ (`hash_blocks`) og sammensmeltning af forældrenoder (`merge_root`):

![Sammenligning af gennemstrømning: MoonBit blake3, Rust blake3 og b3_tree](https://x-0.kdns.fr/ilJj_1HjSSNLbRQfhG_t2M7qvvQVeTb41cpkQTyBi6Q)

- Korte meddelelser (`hash_64b` til `hash_1k`): Enkeltblok med skalare registerstier komprimeres direkte for at undgå forsinkelser fra udsending og SIMD-indlæsning
- Flere blokke og store meddelelser (`hash_16k` til `hash_4m`): Native-målet distribuerer ved kørselstid mellem ARMv8 NEON- og x86 AVX2 / AVX-512-kerner til parallel komprimering af flere blokke baseret på processorens egenskaber
- `hash_blocks_4m` og `merge_root`: Gennemstrømning ved opdeling af Merkle-undtræer med fast størrelse og inkrementel sammensmeltning af roddigeste evalueres; outputtet er byte-for-byte konsistent med `b3_tree`-specifikationen
- Wasm-GC-målet kører skalare registerstier og balancerer derved tværgående platformportabilitet med konsistent output
