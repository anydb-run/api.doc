Op basis van Apple M2 Max (ARM64 / ARMv8 Crypto) en AMD Ryzen AI Max+ 395 (x86_64 / AVX-512 VAES + AES-NI) wordt de doorvoer van `@ihash`, Rust [ihash](https://github.com/u220/ihash) en de MoonBit-standaardbibliotheek `@builtin.Hasher` vergeleken bij berichten van verschillende groottes en CTR-sleutelstroomvulling:

![Vergelijking van de doorvoer van MoonBit ihash, Rust ihash en de standaardbibliotheek](https://x-0.kdns.fr/I4uIvO08D4440cXCjesy9TgTYmlk9KQHWB1oMiPtF6g)

- Kort-berichtsbereik (`hash_16b` tot `hash_256b`): nadruk op de vaste overhead van callconventies, stackframe-voorbereiding en enkele AES-iteratie
- Middelgroot- tot groot-berichtsbereik (`hash_1k` tot `hash_1m`): Native-doelen benutten multikanaals hardware-instructiepipelines voor parallelle verwerking van invoerblokken en halen zo de maximale geheugen- en decoderingsbandbreedte
- `stream_1m`: evaluatie van de uitvoerdoorvoer van `Stream::fill` bij het in bulk genereren van een AES-CTR-sleutelstroom via hardware-instructies
- Wasm-GC-doelen draaien een T-Table AES-implementatie met nul heap-allocatie en garanderen bit-identieke resultaten ten opzichte van de Native- en Rust-referentie-implementaties
