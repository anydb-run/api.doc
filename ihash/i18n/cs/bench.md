Na základě Apple M2 Max (ARM64 / ARMv8 Crypto) a AMD Ryzen AI Max+ 395 (x86_64 / AVX-512 VAES + AES-NI) porovnáváme propustnost `@ihash`, Rust [ihash](https://github.com/u220/ihash) a standardní knihovny MoonBit `@builtin.Hasher` u zpráv různých velikostí a při doplňování klíčového toku CTR:

![Porovnání propustnosti MoonBit ihash, Rust ihash a standardní knihovny](https://x-0.kdns.fr/I4uIvO08D4440cXCjesy9TgTYmlk9KQHWB1oMiPtF6g)

- Rozsah krátkých zpráv (od `hash_16b` do `hash_256b`): zaměřujeme se na pevné náklady spojené s dohodou o volání, přípravou rámce zásobníku a jedním kolem skládání pomocí AES
- Rozsah středně velkých a velkých zpráv (od `hash_1k` do `hash_1m`): nativní cíl paralelně skládá vstupní bloky pomocí vícekanalového hardwarového pipeline instrukcí a využívá maximální propustnost paměťového přístupu a dekódování
- `stream_1m`: vyhodnocení výstupní propustnosti `Stream::fill` při hromadném generování klíčového toku AES-CTR pomocí hardwarových instrukcí
- Cíl Wasm-GC spouští implementaci T-Table AES bez alokace na haldě a zajišťuje bitovou shodu s referenčními implementacemi v Native i Rustu
