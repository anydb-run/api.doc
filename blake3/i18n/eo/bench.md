Surbaze de Apple M2 Max (ARM64 / ARMv8 NEON) kaj AMD Ryzen AI Max+ 395 (x86_64 / AVX-512F+BW + AVX2), komparu la trafluon de `@blake3` kontraŭ la oficiala Rusta `blake3` kaj [b3_tree](https://github.com/u220/b3_tree) ĉe senĉesa enigo, fragmentitaj subarboj (`hash_blocks`) kaj kunigo de patraj nodoj (`merge_root`):

![Trafluokomparo inter MoonBit blake3, Rusta blake3 kaj b3_tree](https://x-0.kdns.fr/ilJj_1HjSSNLbRQfhG_t2M7qvvQVeTb41cpkQTyBi6Q)

- Mallongaj mesaĝoj (de `hash_64b` ĝis `hash_1k`): la skalara registara vojo por unu bloko rekte kunpremas, evitante prokraston de ordigado kaj ŝarĝado de SIMD
- Pluraj blokoj kaj grandaj mesaĝoj (de `hash_16k` ĝis `hash_4m`): la Native-celo dumrulare laŭ la procesoraĵoj distribuas al ARMv8 NEON aŭ x86 AVX2 / AVX-512 paralela kunpremo-kerno por pluraj blokoj
- `hash_blocks_4m` kaj `merge_root`: taksi la trafluon de Merkle-subarboj dividitaj laŭ fiksa grandeco kaj de kreskanta kunigo de radaj resumo; la eligo restas bait-kongrua kun la specifo de `b3_tree`
- La Wasm-GC-celo rulas la skalaran registaran vojon, same garantante plurplatforman porteblecon kaj kongruecon de la eligo
