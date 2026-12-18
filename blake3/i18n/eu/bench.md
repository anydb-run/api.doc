Apple M2 Max (ARM64 / ARMv8 NEON) eta AMD Ryzen AI Max+ 395 (x86_64 / AVX-512F+BW + AVX2) erabiliz, `@blake3`, ofizial Rust `blake3` eta [b3_tree](https://github.com/u220/b3_tree) konparatu dira sarrera jarraituen, bloke-txikien azpi-zuhaitzen (`hash_blocks`) eta guraso-nodoen batuketan (`merge_root`) zama-ahalmena neurtzeko:

![MoonBit blake3, Rust blake3 eta b3_tree-ren zama-ahalmenen konparazioa](https://x-0.kdns.fr/ilJj_1HjSSNLbRQfhG_t2M7qvvQVeTb41cpkQTyBi6Q)

- Mezu laburretan (`hash_64b`-tik `hash_1k`-ra): bloke bakarrikoko erregistro eskalarreko bidea zuzenean konprimitzen da, ordenaketa eta SIMD kargatzearen atzerapenak saihesteko
- Bloke anitzeko eta mezu handietan (`hash_16k`-tik `hash_4m`-ra): helburu natiboak exekuzio-denboran prozesadorearen ezaugarrien arabera banatzen ditu ARMv8 NEON edo x86 AVX2 / AVX-512 bloke anitzeko paraleloko konpresio-kerneleak
- `hash_blocks_4m` eta `merge_root`: tamaina finkoan Merkle azpi-zuhaitzak zatitzearen eta erroaren laburpena modu inkrementalean batuz gero lortutako zama-ahalmena ebaluatzen da; irteerak `b3_tree`-ren espezifikazioarekin byte-mailako koherentzia mantentzen du
- Wasm-GC helburuak erregistro eskalarreko bidea exekutatzen du, plataforma anitzeko eramangarritasuna eta irteeren koherentzia bateratuz
