Ar sail Apple M2 Max (ARM64 / ARMv8 Crypto) ac AMD Ryzen AI Max+ 395 (x86_64 / AVX-512 VAES + AES-NI), cymharwch drawsiant `@ihash`, Rust [ihash](https://github.com/u220/ihash) a `@builtin.Hasher` yn llyfrgell safonol MoonBit ar gyfer negeseuon o wahanol feintiau a llenwi llif allwedd CTR：

![Cymhariaeth drawsiant MoonBit ihash, Rust ihash a'r llyfrgell safonol](https://x-0.kdns.fr/I4uIvO08D4440cXCjesy9TgTYmlk9KQHWB1oMiPtF6g)

- Ystod negeseuon byrion (`hash_16b` i `hash_256b`): canolbwyntio ar fesur cost sefydlog y confensiwn galw, paratoi ffrâm y stac a phlygu AES un rownd
- Ystod negeseuon canolig a mawr (`hash_1k` i `hash_1m`): mae'r targed Native yn blygu blociau mewnbwn yn gyfochrog drwy biblinellau cyfarwyddiadau caledwedd aml-sianel, gan fanteisio ar derfyn band eang mynediad at gof a dadgodio
- `stream_1m`: asesu drawsiant allbwn `Stream::fill` wrth gynhyrchu llif allwedd AES-CTR yn swmp drwy gyfarwyddiadau caledwedd
- Mae'r targed Wasm-GC yn rhedeg gweithrediad T-Table AES heb alwcau hafren, gan sicrhau cyd-fynd ar y lefel bit â gweithrediadau cyfeirio Native a Rust
