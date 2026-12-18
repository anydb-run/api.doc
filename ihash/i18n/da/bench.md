Sammenligning af `@ihash`, Rusts [ihash](https://github.com/u220/ihash) og MoonBits standardbiblioteks `@builtin.Hasher` på Apple M2 Max (ARM64 / ARMv8 Crypto) og AMD Ryzen AI Max+ 395 (x86_64 / AVX-512 VAES + AES-NI) ved beskeder af varierende størrelser og CTR-nøglestrømfylde:

![Gennemstrømning: MoonBit ihash, Rust ihash og standardbiblioteket](https://x-0.kdns.fr/I4uIvO08D4440cXCjesy9TgTYmlk9KQHWB1oMiPtF6g)

- Kortbesked-interval (`hash_16b` til `hash_256b`): Måler den faste overhead for kaldkonvention, stakrammeopbygning og én enkelt AES-foldningsomgang
- Mellem- og langbesked-interval (`hash_1k` til `hash_1m`): Native-målet folder inputblokke parallelle via multikanal hardwareinstruktionspipelines og udnytter båndbreddegrænsen for hukommelsestilgang og afkodning
- `stream_1m`: Vurderer outputgennemstrømningen, når `Stream::fill` batch-genererer AES-CTR-nøglestrømme via hardwareinstruktioner
- Wasm-GC-målet kører en T-Table AES-implementation uden heap-allokering, hvilket sikrer bitvis overensstemmelse med Native- og Rust-referenceimplementeringerne
