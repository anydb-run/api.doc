Basert på Apple M2 Max (ARM64) og AMD Ryzen AI Max+ 395 (x86_64) sammenlignes gjennomstrømming for generering, gjengivelse og verifisering av `@captcha` (Native C/SIMD og Wasm-GC) samt Rust [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify) ved standard lerretsstørrelse:

![Sammenligning av gjennomstrømming mellom MoonBit captcha og Rust captcha_verify](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- Den fullstendige genereringsprosessen måler separat tidsbruken for partikkelgjengivelse og dynamisk WebP-koding. Native-backenden aktiverer partikkelfaser i struct-arrayer, tegning av omgivelseslys med NEON/AVX2 og forgreningsfri antialiasing av lysflekker.
- Utledning av hintkoordinater (`targets`) og klikkverifisering (`verify`) involverer bare beregning av BLAKE3- og WyRand-tilstander, uten koding eller dekoding av pikselbufferen.
- Wasm-GC og Native gir identiske treffposisjoner for hver koordinat under samme konfigurasjon, saltverdi og frø.
