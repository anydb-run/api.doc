Li ser bingeha Apple M2 Max (ARM64 / ARMv8 Crypto) û AMD Ryzen AI Max+ 395 (x86_64 / AVX-512 VAES + AES-NI), berawirdkirina derbasbariya `@ihash` û Rust [ihash](https://github.com/u220/ihash) û pirtûkxaneya standard a MoonBit `@builtin.Hasher` li ser peyamên bi mezinahiyên cuda û dagirtina herikîna kilîdê ya CTR:

![Berawirdkirina derbasbariya ihash a MoonBit, ihash a Rust û pirtûkxaneya standard](https://x-0.kdns.fr/I4uIvO08D4440cXCjesy9TgTYmlk9KQHWB1oMiPtF6g)

- Navbera peyamên kurt (ji `hash_16b` heta `hash_256b`): bi taybetî pîvandina lêçûna sabît a peymana bangkirinê, amadekirina çarçoveya stakê û kurtkirina yekdewra AES
- Navbera peyamên navîn û mezin (ji `hash_1k` heta `hash_1m`): armancên Native bi rêya pipeline a fermanên hardwareyî yên pirkanalî, blokên têketinê bi paralelî kurt dikin û sînorên firehbanda gihîştina bîranînê û dekodkirinê bi kar tînin
- `stream_1m`: nirxandina derbasbariya derxistinê ya `Stream::fill` di hilberîna komî ya herikîna kilîdê ya AES-CTR bi fermanên hardwareyî de
- Armancê Wasm-GC pêkanîna AES a T-Table ya bê veqetandina heapê dixebitîne, da ku bi pêkanînên referansê yên Native û Rust re bit-bi-bit yeksoz bimîne
