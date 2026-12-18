Basert på Apple M2 Max (ARM64 / ARMv8 NEON) og AMD Ryzen AI Max+ 395 (x86_64 / AVX-512F+BW + AVX2), samanliknar vi `@blake3` med den offisielle Rust-utgåva av `blake3` og [b3_tree](https://github.com/u220/b3_tree) for gjennomstrøyming ved kontinuerleg inndata, delte blokksubtrær (`hash_blocks`) og foreldrenodesamanslåing (`merge_root`):

![Gjennomstrøymingssamanlikning mellom MoonBit blake3, Rust blake3 og b3_tree](https://x-0.kdns.fr/ilJj_1HjSSNLbRQfhG_t2M7qvvQVeTb41cpkQTyBi6Q)

- Kortmeldingar (`hash_64b` til `hash_1k`): Éinblokk-scalar-registerstien komprimerer direkte og unngår forsinkingar frå planlegging og SIMD-lasting
- Flerblokker og store meldingar (`hash_16k` til `hash_4m`): Native-målet deler ved køyretid ut ARMv8 NEON- eller x86 AVX2 / AVX-512-kjernar for parallell flerblokk-komprimering basert på prosessoreigenskapar
- `hash_blocks_4m` og `merge_root`: Vurderer gjennomstrøyminga ved inndeling av Merkle-subtrær i faste storleikar og inkrementell samanslåing av rothasjar; utdata er bytevis identiske med `b3_tree`-spesifikasjonen
- Wasm-GC-målet køyrer scalar-registerstien og dekkjer både plattformuavhengig portabilitet og konsistent utdata
