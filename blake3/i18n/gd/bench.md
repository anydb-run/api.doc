A’ cleachdadh Apple M2 Max (ARM64 / ARMv8 NEON) agus AMD Ryzen AI Max+ 395 (x86_64 / AVX-512F+BW + AVX2), coimeas a dhèanamh air trafaig `@blake3`, `blake3` oifigeil Rust, agus [b3_tree](https://github.com/u220/b3_tree) fo chur a-steach leantainneach, fo-chraobhan blocaichte (`hash_blocks`), agus co-aonadh phàrantan (`merge_root`):

![Coimeas trafaig MoonBit blake3, Rust blake3, agus b3_tree](https://x-0.kdns.fr/ilJj_1HjSSNLbRQfhG_t2M7qvvQVeTb41cpkQTyBi6Q)

- Teachdaireachdan goirid (`hash_64b` gu `hash_1k`): compressadh dìreach tro shlighe chlàr-stòir sgiathach aon-bhloca, a’ seachnadh dàil rèiteachaidh agus lànachaidh SIMD
- Iomadh bloca agus teachdaireachdan mòra (`hash_16k` gu `hash_4m`): bidh an t-amas dùthchasach a’ sgaoileadh chridheachan compressaidh ioma-bhloca ARMv8 NEON no x86 AVX2 / AVX-512 a rèir comasan a’ phròiseasair aig àm-ruith
- `hash_blocks_4m` agus `merge_root`: measadh a dhèanamh air trafaig roinneadh fo-chraobhan Merkle gu meudan stèidhichte agus co-aonadh mean-fhàsach geàrr-chunntasan a’ chnò; tha an toradh co-ionann gu leud-bhìdh ri sònrachadh `b3_tree`
- Bidh an t-amas Wasm-GC a’ ruith slighe chlàr-stòir sgiathach, a’ cothromachadh iomadachd thar àrd-ùrlaran agus co-ionannachd an toraidh
