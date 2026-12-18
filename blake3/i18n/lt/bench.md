Remiantis Apple M2 Max (ARM64 / ARMv8 NEON) ir AMD Ryzen AI Max+ 395 (x86_64 / AVX-512F+BW + AVX2), palyginamas `@blake3` su oficialiuoju Rust `blake3` ir [b3_tree](https://github.com/u220/b3_tree) našumas esant nuosekliam įvesties srautui, blokų submedžiams (`hash_blocks`) ir tėvų mazgų sujungimui (`merge_root`):

![MoonBit blake3, Rust blake3 ir b3_tree našumo palyginimas](https://x-0.kdns.fr/ilJj_1HjSSNLbRQfhG_t2M7qvvQVeTb41cpkQTyBi6Q)

- Trumpi pranešimai (`hash_64b` iki `hash_1k`): vieno bloko skaliarinių registrų kelias tiesiogiai suglaudžia, išvengiant suplanavimo ir SIMD įkrovimo delsos
- Keli blokai ir dideli pranešimai (`hash_16k` iki `hash_4m`): Native taikinys vykdymo metu pagal procesoriaus savybes paskirsto ARMv8 NEON arba x86 AVX2 / AVX-512 kelių blokų lygiagretaus glaudinimo branduolį
- `hash_blocks_4m` ir `merge_root`: vertinamas našumas skirstant Merkle submedžius fiksuoto dydžio dalimis ir laipsniškai sujungiant šaknies santrauką, o rezultatas baitų lygmeniu atitinka `b3_tree` specifikaciją
- Wasm-GC taikinys vykdo skaliarinių registrų kelią, užtikrindamas ir perkeliamumą tarp platformų, ir rezultatų nuoseklumą
