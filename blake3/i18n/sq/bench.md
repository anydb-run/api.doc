Duke krahasuar Apple M2 Max (ARM64 / ARMv8 NEON) me AMD Ryzen AI Max+ 395 (x86_64 / AVX-512F+BW + AVX2), krahasohet prodhueshmëria e `@blake3`, `blake3`-it zyrtar të Rust-it dhe [b3_tree](https://github.com/u220/b3_tree) në hyrje të vazhdueshme, në nëndarjet me blloqe (`hash_blocks`) dhe në bashkimin e nyjeve prindërore (`merge_root`):

![Krahasimi i prodhueshmërisë së MoonBit blake3 me Rust blake3 dhe b3_tree](https://x-0.kdns.fr/ilJj_1HjSSNLbRQfhG_t2M7qvvQVeTb41cpkQTyBi6Q)

- Mesazhe të shkurtra (nga `hash_64b` deri në `hash_1k`): kompresimi i drejtpërdrejtë i rrugës së regjistrave skalarë në një bllok, duke shmangur vonesat e planifikimit dhe të ngarkimit SIMD
- Shumë blloqe dhe mesazhe të mëdha (nga `hash_16k` deri në `hash_4m`): objektivi Native shpërndan në kohën e ekzekutimit sipas vetive të procesorit bërthamat e kompresimit paralel me shumë blloqe për ARMv8 NEON ose x86 AVX2 / AVX-512
- `hash_blocks_4m` dhe `merge_root`: vlerësohet prodhueshmëria e ndarjes së nëndarjeve Merkle sipas madhësisë së fiksuar dhe e bashkimit shtesë të përmbledhjes së rrënjës; dalja ruhet identike bajt për bajt me specifikimin e `b3_tree`
- Objektivi Wasm-GC ekzekuton rrugën e regjistrave skalarë, duke ruajtur njëkohësisht portueshmërinë ndërmjet platformave dhe konformitetin e daljes
