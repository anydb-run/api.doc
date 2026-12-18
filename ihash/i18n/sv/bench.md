Baserat på Apple M2 Max (ARM64 / ARMv8 Crypto) och AMD Ryzen AI Max+ 395 (x86_64 / AVX-512 VAES + AES-NI), jämförelse av genomströmning för `@ihash`, Rusts [ihash](https://github.com/u220/ihash) samt MoonBits standardbibliotek `@builtin.Hasher` vid meddelanden i olika storlekar och CTR-nyckelströmsfyllning:

![Genomströmningsjämförelse mellan MoonBit ihash, Rust ihash och standardbiblioteket](https://x-0.kdns.fr/I4uIvO08D4440cXCjesy9TgTYmlk9KQHWB1oMiPtF6g)

- Kortmeddelandeintervall (från `hash_16b` till `hash_256b`): Fokus på den fasta overheaden för anropskonventioner, stackramsförberedelse och enstaka AES-fällning
- Mellan- till stort meddelandeintervall (från `hash_1k` till `hash_1m`): Native-målet fäller inmatningsblock parallellt via en flerkanalig pipeline av hårdvaruinstruktioner och utnyttjar den maximala bandbredden för minnesåtkomst och avkodning
- `stream_1m`: Utvärderar utdatagenomströmningen när `Stream::fill` genererar AES-CTR-nyckelströmmar i bulk via hårdvaruinstruktioner
- Wasm-GC-målet kör en T-Table AES-implementation utan heap-allokering och säkerställer bitexakt överensstämmelse med Native- och Rust-referensimplementationerna
