Az Apple M2 Max (ARM64 / ARMv8 NEON) és az AMD Ryzen AI Max+ 395 (x86_64 / AVX-512F+BW + AVX2) alapján összehasonlítva a `@blake3`, a hivatalos Rust `blake3`, valamint a [b3_tree](https://github.com/u220/b3_tree) átviteli teljesítményét folyamatos bemenet, tömbös részfák (`hash_blocks`) és szülőcsomópont-egyesítés (`merge_root`) esetén:

![A MoonBit blake3, a Rust blake3 és a b3_tree átviteli teljesítményének összehasonlítása](https://x-0.kdns.fr/ilJj_1HjSSNLbRQfhG_t2M7qvvQVeTb41cpkQTyBi6Q)

- Rövid üzenetek (`hash_64b`-től `hash_1k`-ig): az egyetlen tömbös skaláris regiszterútvonal közvetlen tömörítést végez, elkerülve az ütemezési és SIMD betöltési késleltetéseket
- Többtömbös és nagy üzenetek (`hash_16k`-tól `hash_4m`-ig): a Native cél futásidőben a processzor képességei alapján osztja szét az ARMv8 NEON vagy az x86 AVX2 / AVX-512 többtömbös párhuzamos tömörítési magokat
- `hash_blocks_4m` és `merge_root`: a rögzített méretű Merkle-részfa-felosztás és a gyökér-összefoglaló fokozatos egyesítésének átviteli teljesítménye; a kimenet bájt-identikus a `b3_tree` specifikációval
- A Wasm-GC célplatformon skaláris regiszterútvonal fut, egyensúlyt teremtve a platformok közötti hordozhatóság és a kimeneti konzisztencia között
