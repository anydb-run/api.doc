Apple M2 Max (ARM64 / ARMv8 NEON) ja AMD Ryzen AI Max+ 395 (x86_64 / AVX-512F+BW + AVX2) alusel võrreldakse `@blake3`, ametliku Rusti `blake3` ning [b3_tree](https://github.com/u220/b3_tree) läbilaskevõimet järjepidulise sisendi, plokkide alampuu (`hash_blocks`) ning vanem-sõlme ühendamise (`merge_root`) korral:

![MoonBiti blake3, Rusti blake3 ja b3_tree läbilaskevõime võrdlus](https://x-0.kdns.fr/ilJj_1HjSSNLbRQfhG_t2M7qvvQVeTb41cpkQTyBi6Q)

- Lühisõnumid (`hash_64b` kuni `hash_1k`): ühe ploki skalaarregisteri teel toimub otsene kompressioon, vältides sündustamise ja SIMD-laadimise viivitusi
- Mitu plokki ja suured sõnumid (`hash_16k` kuni `hash_4m`): Native sihtmärk jaotab käivitusaegsel protsessori omaduste põhjal ARMv8 NEON-i või x86 AVX2 / AVX-512 mitmeplokilised paralleelsed kompressioontuumad
- `hash_blocks_4m` ja `merge_root`: hindatakse fikseeritud suurusega Merkle alampuu tükeldamise ning juuresumma järkjärgulise ühendamise läbilaskevõimet, väljund on baitide tasemel kooskõlas `b3_tree` spetsifikatsiooniga
- Wasm-GC sihtmärk töötab skalaarregisteri teel, tagades nii platvormidevahelise ülekanduvuse kui ka väljundi järjepidevuse
