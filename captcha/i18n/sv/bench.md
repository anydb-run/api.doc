Baserat på Apple M2 Max (ARM64) och AMD Ryzen AI Max+ 395 (x86_64) jämförs genomströmningen för generering, rendering och verifiering av `@captcha` (Native C/SIMD och Wasm-GC) samt Rust [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify) vid standardstorlek på arbetsytan:

![Jämförelse av genomströmning mellan MoonBit captcha och Rust captcha_verify](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- I den fullständiga genereringsprocessen mäts tidsåtgången för partikelrendering respektive dynamisk WebP-kodning separat; Native-baketet aktiverar partikelfaser i strukturarrayer, NEON / AVX2-omgivningsljusritning samt förgreningsfri antialiasing av ljusfläckar
- Tipskoordinathärledning (`targets`) och klickverifiering (`verify`) involverar endast statusberäkningar för BLAKE3 och WyRand, utan kodning eller avkodning av pixelbuffertar
- Wasm-GC och Native producerar per koordinat identiska träffpositioner vid samma konfiguration, saltvärde och startvärde
