Op grond van Apple M2 Max (ARM64 / ARMv8 Crypto) en AMD Ryzen AI Max+ 395 (x86_64 / AVX-512 VAES + AES-NI) word die deurspoed van `@ihash`, Rust se [ihash](https://github.com/u220/ihash) en MoonBit se standaardbibliotheek `@builtin.Hasher` by verskillende boodskapgroottes en met CTR-sleutelstroomopvulling vergelyk:

![Vergelyking van deurspoed tussen MoonBit ihash, Rust ihash en die standaardbibliotheek](https://x-0.kdns.fr/I4uIvO08D4440cXCjesy9TgTYmlk9KQHWB1oMiPtF6g)

- Kortboodskapinterval (van `hash_16b` tot `hash_256b`): fokus op die vaste oorkop van oproepkonvensies, stapelraamvoorbereiding en enkelrondte AES-inklapping
- Middelgroot- tot grootboodskapinterval (van `hash_1k` tot `hash_1m`): die Native-doel gebruik multikanaal hardware-instruksiepipelynes om invoerblokke parallel in te klip en die maksimum geheugetoegangs- en ontkodingsbandbreedte te benut
- `stream_1m`: evalueer die uitvoerdeurspoed van `Stream::fill` wat AES-CTR-sleutelstrome in bondels met hardware-instruksies genereer
- Die Wasm-GC-doel voer 'n T-Table AES-implementering sonder hoopietoewysing uit, wat bitvirbit-konsekwentheid met die Native- en Rust-verwysingsimplementerings verseker
