Remiantis Apple M2 Max (ARM64 / ARMv8 Crypto) ir AMD Ryzen AI Max+ 395 (x86_64 / AVX-512 VAES + AES-NI), palyginami `@ihash`, Rust [ihash](https://github.com/u220/ihash) bei MoonBit standartinės bibliotekos `@builtin.Hasher` našumas, apdorojant įvairaus dydžio pranešimus ir CTR raktų srauto papildymą:

![MoonBit ihash, Rust ihash ir standartinės bibliotekos našumo palyginimas](https://x-0.kdns.fr/I4uIvO08D4440cXCjesy9TgTYmlk9KQHWB1oMiPtF6g)

- Trumpų pranešimų intervalas (nuo `hash_16b` iki `hash_256b`): daugiausia vertinami skambučio konvencijos, krūvinio lizdo paruošimo ir vieno AES sulenkimo ciklo fiksuotos sąnaudos
- Vidutinių ir didelių pranešimų intervalas (nuo `hash_1k` iki `hash_1m`): Native tikslinėje platformoje kelių kanalų aparatinės įrangos instrukcijų konvejeriai lygiagrečiai sulenka įvesties blokus, pasiekdami atminties prieigos ir dekodavimo pralaidumo ribas
- `stream_1m`: vertinamas `Stream::fill` išvesties našumas, kai aparatinės įrangos instrukcijos masiškai generuoja AES-CTR raktų srautą
- Wasm-GC tikslinėje platformoje veikia T-Table AES implementacija be krūvos paskirstymo, užtikrinanti bitų lygmenio atitiktį su Native ir Rust etaloninėmis implementacijomis
