Na základe Apple M2 Max (ARM64 / ARMv8 Crypto) a AMD Ryzen AI Max+ 395 (x86_64 / AVX-512 VAES + AES-NI) porovnanie prietoku `@ihash`, Rust [ihash](https://github.com/u220/ihash) a štandardnej knižnice MoonBit `@builtin.Hasher` pri správach rôznych veľkostí a dopĺňaní kľúčového toku CTR:

![Porovnanie prietoku MoonBit ihash, Rust ihash a štandardnej knižnice](https://x-0.kdns.fr/I4uIvO08D4440cXCjesy9TgTYmlk9KQHWB1oMiPtF6g)

- Oblasť krátkych správ (od `hash_16b` po `hash_256b`): zameranie na meranie fixných nákladov dohody o volaní, prípravy rámca zásobníka a jedného kola zloženia AES
- Oblasť stredne veľkých a veľkých správ (od `hash_1k` po `hash_1m`): natívny cieľ pomocou viackanálového hardvérového inštrukčného potrubia paralelne zkladie vstupné bloky, čím naplno využíva hornú hranicu priepustnosti pamäťového prístupu a dekódovania
- `stream_1m`: hodnotenie výstupného prietoku `Stream::fill` pri hromadnej generácii kľúčového toku AES-CTR pomocou hardvérových inštrukcií
- Cieľ Wasm-GC spúšťa implementáciu AES s T-Table bez alokácie na kope, čím zaručuje bitovú zhodu s referenčnými implementáciami Native a Rust
