Op basis van Apple M2 Max (ARM64) en AMD Ryzen AI Max+ 395 (x86_64) wordt bij de standaard canvasgrootte de doorvoer van `@captcha` (Native C/SIMD en Wasm-GC) en Rust [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify) vergeleken voor generatie, rendering en verificatie:

![Vergelijking van de doorvoer van MoonBit captcha en Rust captcha_verify](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- Het volledige generatieproces registreert de doorlooptijd van partikelrendering en dynamische WebP-codering afzonderlijk; de Native-backend zet SoA-partikelfasen, NEON / AVX2 skylight-rendering en branchless lichtvlek-aliasing in
- De afleiding van de aanwijzingscoördinaten (`targets`) en de klikverificatie (`verify`) omvatten enkel de statusberekening van BLAKE3 en WyRand; codering of decodering van de pixelbuffer is niet nodig
- Wasm-GC en Native produceren onder dezelfde configuratie, zoutwaarde en seed exact overeenstemmende trefferposities per coördinaat
