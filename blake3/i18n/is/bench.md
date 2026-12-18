Með hliðsjón af Apple M2 Max (ARM64 / ARMv8 NEON) og AMD Ryzen AI Max+ 395 (x86_64 / AVX-512F+BW + AVX2) er borinn saman yfirferðarhraði `@blake3`, opinbera Rust `blake3` og [b3_tree](https://github.com/u220/b3_tree) við samfelld inntök, skiptingu í undirtré með `hash_blocks` og samruna móðurnóta með `merge_root`:

![Samanburður á yfirferðarhraða MoonBit blake3, Rust blake3 og b3_tree](https://x-0.kdns.fr/ilJj_1HjSSNLbRQfhG_t2M7qvvQVeTb41cpkQTyBi6Q)

- Stutt skilaboð (`hash_64b` til `hash_1k`): Einblokkarleið með stöðuskrár þjappar beint og forðast töf vegna skipulagningar og SIMD-hleðslu
- Fleiri blokkir og stór skilaboð (`hash_16k` til `hash_4m`): Native-markmiðið dreifir á keyrslutíma eftir eiginleikum örgjörvans til ARMv8 NEON- eða x86 AVX2 / AVX-512-kjarna fyrir samhliða þjöppun fleiri blokka
- `hash_blocks_4m` og `merge_root`: Metið yfirferðarhraða við að skipta Merkle-undirtré í blokkir af föstu stærð og samruna rótarsamantektir í áföngum; úttakið er bítasamkvæmt staðli `b3_tree`
- Wasm-GC-markmiðið keyrir leið með stöðuskrár og tryggir jafnframt færanleika milli stýrikerfa og samkvæmni úttaks
