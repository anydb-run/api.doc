Na temelju Apple M2 Max (ARM64 / ARMv8 NEON) i AMD Ryzen AI Max+ 395 (x86_64 / AVX-512F+BW + AVX2), usporedba propusnosti `@blake3`, službenog Rust `blake3` i [b3_tree](https://github.com/u220/b3_tree) pri kontinuiranom ulazu, podstablima u blokovima (`hash_blocks`) i spajanju roditeljskih čvorova (`merge_root`):

![Usporedba propusnosti MoonBit blake3, Rust blake3 i b3_tree](https://x-0.kdns.fr/ilJj_1HjSSNLbRQfhG_t2M7qvvQVeTb41cpkQTyBi6Q)

- Kratke poruke (`hash_64b` do `hash_1k`): putanja skalarnih registara za jedan blok izravno komprimira, izbjegavajući kašnjenje raspoređivanja i učitavanja SIMD-a
- Više blokova i velike poruke (`hash_16k` do `hash_4m`): nativna meta tijekom izvršavanja distribuira ARMv8 NEON ili x86 AVX2 / AVX-512 jezgre za paralelnu kompresiju više blokova, ovisno o značajkama procesora
- `hash_blocks_4m` i `merge_root`: procjena propusnosti za particioniranje Merkleovih podstabala na fiksne veličine i inkrementalno spajanje korijenskog sažetka, uz izlaz bajt po bajt usklađen sa specifikacijom `b3_tree`
- Meta Wasm-GC izvršava putanju skalarnih registara, osiguravajući istodobno prenosivost među platformama i dosljednost izlaza
