Na podlagi Apple M2 Max (ARM64 / ARMv8 Crypto) in AMD Ryzen AI Max+ 395 (x86_64 / AVX-512 VAES + AES-NI) primerjava prepustnosti `@ihash`, Rustovega [ihash](https://github.com/u220/ihash) in standardne knjižnice MoonBit `@builtin.Hasher` pri sporočilih različnih velikosti in polnjenju ključnega toka CTR:

![Primerjava prepustnosti MoonBit ihash, Rust ihash in standardne knjižnice](https://x-0.kdns.fr/I4uIvO08D4440cXCjesy9TgTYmlk9KQHWB1oMiPtF6g)

- Območje kratkih sporočil (od `hash_16b` do `hash_256b`): osredotočeno na merjenje stalnih stroškov sklicne konvencije, priprave okvirja sklada in enega cikla AES-zlaganja
- Območje srednje velikih in velikih sporočil (od `hash_1k` do `hash_1m`): ciljna platforma Native s pomočjo večkanalnega cevovoda strojnih navodil vzporedno zlaganje vhodnih blokov, izkorišča največjo prepustnost pomnilniškega dostopa in dekodiranja
- `stream_1m`: ocenjevanje izhodne prepustnosti funkcije `Stream::fill` pri množičnem ustvarjanju ključnega toka AES-CTR s strojnimi navodili
- Ciljna platforma Wasm-GC izvaja implementacijo AES s T-table brez alokacije na kupu in zagotavlja bitno enako izvedbo kot referenčni implementaciji Native in Rust
