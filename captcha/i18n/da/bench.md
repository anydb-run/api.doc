Baseret på Apple M2 Max (ARM64) og AMD Ryzen AI Max+ 395 (x86_64) sammenlignes gennemstrømning for generering, gengivelse og verifikation af `@captcha` (Native C/SIMD og Wasm-GC) samt Rust [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify) ved standard lærredsstørrelse:

![Gennemstrømningssammenligning af MoonBit captcha og Rust captcha_verify](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- Den fulde genereringsproces registrerer tidsforbruget for partikelgengivelse og dynamisk WebP-kodning separat. Native-backend'en aktiverer partikelfaser baseret på struktarray, NEON/AVX2-omgivelseslysgengivelse og forgreningsfri aliasing af lyspletter
- Koordinatudledning for hints (`targets`) og klikverifikation (`verify`) involverer kun beregning af BLAKE3- og WyRand-tilstande og kræver hverken kodning eller afkodning af pixelbuffere
- Wasm-GC og Native producerer identiske treffepunkter koordinat for koordinat under samme konfiguration, saltværdi og seed
