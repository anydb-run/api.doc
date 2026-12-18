Basert på Apple M2 Max (ARM64 / ARMv8 Crypto) og AMD Ryzen AI Max+ 395 (x86_64 / AVX-512 VAES + AES-NI), samanliknar vi gjennomstrøyminga til `@ihash`, Rust [ihash](https://github.com/u220/ihash) og standardbiblioteket `@builtin.Hasher` i MoonBit ved meldingar i fleire storleikar og CTR-nøkkelstrømfylling:

![Samanlikning av gjennomstrøyming: MoonBit ihash, Rust ihash og standardbiblioteket](https://x-0.kdns.fr/I4uIvO08D4440cXCjesy9TgTYmlk9KQHWB1oMiPtF6g)

- Kortmeldingsintervallet (frå `hash_16b` til `hash_256b`): målar faste kostnader ved kallkonvensjonar, oppretting av stakkrammar og éin runde med AES-folding
- Mellomstore og store meldingar (frå `hash_1k` til `hash_1m`): Native-målet nyttar fleirkanalet pipeining av maskininstruksjonar for å folda inngangsblokker parallelt og utnyttar den øvre grensa for minnetilgang og avkodingsbandbreidd
- `stream_1m`: vurderer utdatagjennomstrøyminga til `Stream::fill` som genererer AES-CTR-nøkkelstraum i parti med maskininstruksjonar
- Wasm-GC-målet køyrer ei T-Table AES-implementasjon utan heap-tilordningar og sikrar at resultatet er bitvis identisk med referanseimplementasjonane i Native og Rust
