Op grond van Apple M2 Max (ARM64 / ARMv8 NEON) en AMD Ryzen AI Max+ 395 (x86_64 / AVX-512F+BW + AVX2) word die deurspoed van `@blake3` vergelyk met die amptelike Rust `blake3` en [b3_tree](https://github.com/u220/b3_tree) onder aaneenlopende invoer, subbome in blokke (`hash_blocks`) en ouerknoop-saamvoeging (`merge_root`):

![Vergelyking van deurspoed tussen MoonBit blake3, Rust blake3 en b3_tree](https://x-0.kdns.fr/ilJj_1HjSSNLbRQfhG_t2M7qvvQVeTb41cpkQTyBi6Q)

- Kort boodskappe (`hash_64b` tot `hash_1k`): die skalêre registerroete vir 'n enkele blok komprimeer direk, wat skedulerings- en SIMD-laai-vertraging vermy
- Meervoudige blokke en groot boodskappe (`hash_16k` tot `hash_4m`): die Native-teiken versprei tydens uitvoering na gelang van die verwerker se vermoëns na parallelle meervoudige-blok-kompresiekernels vir ARMv8 NEON of x86 AVX2 / AVX-512
- `hash_blocks_4m` en `merge_root`: evalueer die deurspoed van Merkle-subbome wat volgens vaste groottes verdeel word, asook die inkrementele saamvoeging van wortelopsommings; die uitvoer bly byte-volledig konsekwent met die `b3_tree`-spesifikasie
- Die Wasm-GC-teiken voer die skalêre registerroete uit en balanseer sodoende kruisplatformdraagbaarheid met uitvoerkonsekwentheid
