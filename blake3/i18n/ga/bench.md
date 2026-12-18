Bunaithe ar Apple M2 Max (ARM64 / ARMv8 NEON) agus ar AMD Ryzen AI Max+ 395 (x86_64 / AVX-512F+BW + AVX2), déantar comparáid idir toradh-trastain `@blake3` agus `blake3` oifigiúil Rust agus [b3_tree](https://github.com/u220/b3_tree) faoinaonad isteach leanúnach, foichrann bloic (`hash_blocks`) agus comhtháthú nód tuisimhe (`merge_root`):

![Comparáid idir toradh-trastain MoonBit blake3, Rust blake3 agus b3_tree](https://x-0.kdns.fr/ilJj_1HjSSNLbRQfhG_t2M7qvvQVeTb41cpkQTyBi6Q)

- Teachtaireachtaí gearra (`hash_64b` go `hash_1k`): déantar díchóiriú díreach ar an mbealach clár-stórála scálach aonbhloic, ag seachaint moill sceidealaithe agus moill luchtaithe SIMD
- Bloic iolracha agus teachtaireachtaí móra (`hash_16k` go `hash_4m`): roinneann an sprioc Native, ag an am rite, croíthe díchóiriú comhthráite ilbhloic ARMv8 NEON nó x86 AVX2 / AVX-512 de réir saintréithe an phróiseora
- `hash_blocks_4m` agus `merge_root`: déantar meáchan toradh-trastain roinnte foichrannna Merkle de réir méideanna seasta agus comhtháthú méadaitheach bhagartais bhunaithe a mheas; coinníonn an t-aschur comhsheasmhacht baithe le caighdeán `b3_tree`
- Feidhmíonn an sprioc Wasm-GC an bealach clár-stórála scálach, ag cothromaíocht iompartha ilardánach le comhsheasmhacht aschuir
