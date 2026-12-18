Na temelju Apple M2 Max (ARM64 / ARMv8 Crypto) i AMD Ryzen AI Max+ 395 (x86_64 / AVX-512 VAES + AES-NI), usporedba probojnosti `@ihash`-a, Rustova [ihash](https://github.com/u220/ihash) i standardne biblioteke MoonBit `@builtin.Hasher` pri obradi poruka različitih veličina i popunjavanju ključnog toka CTR-om:

![Usporedba probojnosti MoonBit ihash-a, Rust ihash-a i standardne biblioteke](https://x-0.kdns.fr/I4uIvO08D4440cXCjesy9TgTYmlk9KQHWB1oMiPtF6g)

- Razdoblje kratkih poruka (od `hash_16b` do `hash_256b`): prvenstveno se procjenjuju fiksni troškovi poziva, pripreme steka i jednog ciklusa AES-svijanja
- Razdoblje srednjih i velikih poruka (od `hash_1k` do `hash_1m`): nativna ciljna platforma paralelno svija ulazne blokove višekanalnim hardverskim uputama, iskorištavajući maksimalnu propusnost pristupa memoriji i dekodiranja
- `stream_1m`: procjena izlazne probojnosti `Stream::fill` pri masovnom generiranju AES-CTR ključnog toka hardverskim uputama
- Wasm-GC ciljna platforma izvršava implementaciju AES-a s T-tablicom bez dodjele na hrpi, osiguravajući bitnu usklađenost s referentnim implementacijama za Native i Rust
