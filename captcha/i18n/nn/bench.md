Basert på Apple M2 Max (ARM64) og AMD Ryzen AI Max+ 395 (x86_64) samanliknar vi, ved standard lerretsstorleik, gjennomstrøyminga for generering, gjengiving og validering av `@captcha` (Native C/SIMD og Wasm-GC) og Rust [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify):

![Samanlikning av gjennomstrøyming mellom MoonBit-captcha og Rust captcha_verify](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- I den fullstendige genereringsprosessen blir tidsbruken for partikkelgjengiving og dynamisk WebP-koding rekna kvar for seg; native-bakenden nyttar partikkelfasar i strukturarray, NEON / AVX2-lysutteikning og forgreiningsfri forgreiningsfri lysflekkantialiasing
- Koordinatutleiinga for hintane (`targets`) og klikkvalideringa (`verify`) omfattar berre tilstandsrekning med BLAKE3 og WyRand og krev ikkje koding eller dekoding av pikselbufferten
- Wasm-GC og Native gjev, med same konfigurasjon, saltverdi og frø, treffposisjonar som stemmer overeins for kvar enkel koordinat
