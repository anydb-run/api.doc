Ar sail Apple M2 Max (ARM64 / ARMv8 NEON) a AMD Ryzen AI Max+ 395 (x86_64 / AVX-512F+BW + AVX2), cymhariaeth `@blake3` â `blake3` swyddogol Rust a [b3_tree](https://github.com/u220/b3_tree) o dan drawsnewid fewnbwn parhaus, coed is-rhan blocio (`hash_blocks`) a chyfuno nodau rhiant (`merge_root`):

![Cymhariaeth drawsnewid MoonBit blake3 â Rust blake3 a b3_tree](https://x-0.kdns.fr/ilJj_1HjSSNLbRQfhG_t2M7qvvQVeTb41cpkQTyBi6Q)

- Negeseuon byrion (`hash_64b` i `hash_1k`): cywasgu'n uniongyrchol drwy lwybr cofrestri sgalar un bloc, gan osgoi oedi trefnu a llwytho SIMD
- Blociau lluosog a negeseuon mawr (`hash_16k` i `hash_4m`): mae'r targed Native yn dosbarthu ar y pryd rhwng cronfeydd cywasgu paralel blociau lluosog ARMv8 NEON neu x86 AVX2 / AVX-512 yn ôl nodweddion y brosesor
- `hash_blocks_4m` a `merge_root`: asesu trawsnewid rannu coed is-rhan Merkle yn ôl maint sefydlog a chyfuno crynodeb y gwreiddyn yn ychwanegol, gan gadw'r allbwn yn gyson o ran bytebau â safon `b3_tree`
- Mae'r targed Wasm-GC yn rhedeg lwybr cofrestri sgalar, gan gydbwyso cludadwyedd traws-lwyfannau ag unffurfiaeth y allbwn
