Pe baza Apple M2 Max (ARM64 / ARMv8 Crypto) și AMD Ryzen AI Max+ 395 (x86_64 / AVX-512 VAES + AES-NI), se compară `@ihash` cu Rust [ihash](https://github.com/u220/ihash) și `@builtin.Hasher` din biblioteca standard MoonBit în ceea ce privește debitul pentru mesaje de dimensiuni variate și umplere cu flux de chei CTR:

![Comparația debitului între MoonBit ihash, Rust ihash și biblioteca standard](https://x-0.kdns.fr/I4uIvO08D4440cXCjesy9TgTYmlk9KQHWB1oMiPtF6g)

- Intervalul de mesaje scurte (de la `hash_16b` la `hash_256b`): se evaluează în principal overhead-ul fix al convenției de apel, al pregătirii cadrului de stivă și al unei singure runde de compresie AES
- Intervalul de mesaje medii și mari (de la `hash_1k` la `hash_1m`): ținta Native utilizează pipeline-uri paralele de instrucțiuni hardware multi-canal pentru a comprima blocurile de intrare, valorificând lățimea de bandă maximă a memoriei și a decodării
- `stream_1m`: evaluează debitul de ieșire al `Stream::fill` în generarea în masă a fluxului de chei AES-CTR prin instrucțiuni hardware
- Ținta Wasm-GC execută o implementare AES T-Table fără alocări pe heap, asigurând consistența la nivel de biți cu implementările de referință Native și Rust
