Balstoties uz Apple M2 Max (ARM64 / ARMv8 NEON) un AMD Ryzen AI Max+ 395 (x86_64 / AVX-512F+BW + AVX2), salīdzina `@blake3`, oficiālo Rust `blake3` un [b3_tree](https://github.com/u220/b3_tree) caurlaidi nepārtrauktas ievades, bloku apakškoku (`hash_blocks`) un vecāku mezglu apvienošanas (`merge_root`) scenārijos:

![MoonBit blake3, Rust blake3 un b3_tree caurlaides salīdzinājums](https://x-0.kdns.fr/ilJj_1HjSSNLbRQfhG_t2M7qvvQVeTb41cpkQTyBi6Q)

- Īsas ziņas (no `hash_64b` līdz `hash_1k`): viena bloka skalāro reģistru ceļš kompresē tieši, izvairoties no plānošanas un SIMD ielādes aiztures
- Vairāki bloki un lielas ziņas (no `hash_16k` līdz `hash_4m`): Native mērķis izpildlaikā pēc procesora iespējām izvēlas ARMv8 NEON vai x86 AVX2 / AVX-512 kodu vairāku bloku paralēlai kompresijai
- `hash_blocks_4m` un `merge_root`: novērtēt caurlaidi, Merkle apakškokus sadalot fiksēta izmēra blokos un pieaugoši apvienojot saknes hašus; izvadei jābūt baitu līmenī saderīgai ar `b3_tree` specifikāciju
- Wasm-GC mērķis izpilda skalāro reģistru ceļu, apvienojot pārcelšanas iespējas starp platformām ar izvedes saderību
