Surbaze de Apple M2 Max (ARM64 / ARMv8 Crypto) kaj AMD Ryzen AI Max+ 395 (x86_64 / AVX-512 VAES + AES-NI), komparu la trapasecon de `@ihash`, Rust [ihash](https://github.com/u220/ihash) kaj la MoonBit-norma biblioteko `@builtin.Hasher` por mesaĝoj de diversaj grandecoj kaj sub CTR-ŝlosilflua plenigo:

![Komparo de la trapaseco de MoonBit ihash, Rust ihash kaj la norma biblioteko](https://x-0.kdns.fr/I4uIvO08D4440cXCjesy9TgTYmlk9KQHWB1oMiPtF6g)

- Intervalo de mallongaj mesaĝoj (de `hash_16b` ĝis `hash_256b`): ĉefe mezuras la fiksajn kromkostojn de vokokonvencio, stakramo-preparado kaj unuopa AES-faldado
- Intervalo de mezgrandaj kaj grandaj mesaĝoj (de `hash_1k` ĝis `hash_1m`): la nativa celo paralele faldas enirajn blokojn per plurkanala aparatar-instrukcia pipo, atingante la maksimumajn rapidecojn de memoraliro kaj malkodado
- `stream_1m`: taksas la eliran trapasecon de `Stream::fill`, kiu amase generas AES-CTR-ŝlosilfluojn per aparataraj instrukcioj
- La Wasm-GC-celo rulas T-Table-AES-implementon sen heap-allocado, garantante bitan kongruecon kun la nativaj kaj Rustaj referencaj implementoj
