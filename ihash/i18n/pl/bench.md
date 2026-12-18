Na platformach Apple M2 Max (ARM64 / ARMv8 Crypto) i AMD Ryzen AI Max+ 395 (x86_64 / AVX-512 VAES + AES-NI) porównano przepustowość `@ihash`, Rust [ihash](https://github.com/u220/ihash) oraz standardowej biblioteki MoonBit `@builtin.Hasher` przy komunikatach o różnej długości i wypełnianiu strumienia kluczy CTR:

![Porównanie przepustowości MoonBit ihash, Rust ihash oraz biblioteki standardowej](https://x-0.kdns.fr/I4uIvO08D4440cXCjesy9TgTYmlk9KQHWB1oMiPtF6g)

- Zakres krótkich komunikatów (od `hash_16b` do `hash_256b`): pomiar stałych narzutów związanych z umową wywołania, przygotowaniem ramki stosu i pojedynczą rundą składania AES
- Zakres komunikatów średnich i dużych (od `hash_1k` do `hash_1m`): cel Native równolegle składa bloki wejściowe w wielokanałowych potokach instrukcji sprzętowych, wykorzystując maksymalną przepustowość pamięci i dekodowania
- `stream_1m`: ocena przepustowości wyjściowej `Stream::fill` przy masowym generowaniu strumienia kluczy AES-CTR za pomocą instrukcji sprzętowych
- W celu Wasm-GC uruchomiono implementację AES T-Table bez alokacji na stercie, zapewniając zgodność bitową z implementacjami referencyjnymi Native i Rust
