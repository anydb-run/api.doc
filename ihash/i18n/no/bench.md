Basert på Apple M2 Max (ARM64 / ARMv8 Crypto) og AMD Ryzen AI Max+ 395 (x86_64 / AVX-512 VAES + AES-NI) sammenlignes `@ihash` med Rust [ihash](https://github.com/u220/ihash) og standardbiblioteket i MoonBit `@builtin.Hasher` med hensyn til gjennomstrømning ved meldinger i ulike størrelser og utfylling av CTR-nøkkelstrøm:

![Sammenligning av gjennomstrømning for MoonBit ihash, Rust ihash og standardbiblioteket](https://x-0.kdns.fr/I4uIvO08D4440cXCjesy9TgTYmlk9KQHWB1oMiPtF6g)

- Intervallet for korte meldinger (fra `hash_16b` til `hash_256b`): Måler i hovedsak den faste overhoden for anropskonvensjoner, oppsett av stabelrammer og én runde med AES-folding
- Intervallet for mellomstore og store meldinger (fra `hash_1k` til `hash_1m`): Native-målet bruker flerkanals maskinvareinstruksjoner i en pipeline for å parallellisere folding av inngangsblokker og utnytte den maksimale minne- og avkodningsbåndbredden
- `stream_1m`: Vurderer utdatagjennomstrømningen når `Stream::fill` genererer AES-CTR-nøkkelstrøm i partier ved hjelp av maskinvareinstruksjoner
- Wasm-GC-målet kjører en T-Table AES-implementasjon uten heap-tilordninger og sikrer bit-for-bit-samsvar med referanseimplementasjonene i Native og Rust
