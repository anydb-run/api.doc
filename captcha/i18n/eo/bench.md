Surbaze de Apple M2 Max (ARM64) kaj AMD Ryzen AI Max+ 395 (x86_64), komparu la generan, rendan kaj kontrolan traktokapablon de `@captcha` (Nativa C/SIMD kaj Wasm-GC) kaj Rust [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify) sub la defaŭlta kanvasa grandeco:

![Komparo de la traktokapablo inter MoonBit captcha kaj Rust captcha_verify](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- La kompleta genera procezo aparte kalkulas la daŭron de partikla rendado kaj dinamika WebP-kodado; la Nativa backendo aktivigas partiklajn fazojn per strukturaĵaj vektoroj, NEON / AVX2-ĉiellan desegnadon kaj senbranĉan supermetadon de lummakuloj
- La dedukto de indikaj koordinatoj (`targets`) kaj la kontrolado de klakoj (`verify`) koncernas nur statan kalkulon de BLAKE3 kaj WyRand, sen bezono kodadi aŭ malkodadi pikselan buferon
- Wasm-GC kaj la Nativa backendo, kun samaj agordoj, saloj kaj semoj, produktas traflokojn je ĉiu koordinato identajn
