Basant-se en Apple M2 Max (ARM64) i AMD Ryzen AI Max+ 395 (x86_64), es compara el rendiment de generació, renderització i verificació de `@captcha` (C natiu/SIMD i Wasm-GC) i de Rust [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify) amb la mida de llenç per defecte:

![Comparativa del rendiment de MoonBit captcha i Rust captcha_verify](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- El procés complet de generació mesura per separat el temps de renderització de partícules i el de codificació WebP dinàmica; el backend natiu activa fases de partícules amb arrays d'estructures, dibuix de llum ambient amb NEON / AVX2 i superposició d'artefactes lluminosos sense bifurcacions
- La deducció de coordenades de referència (`targets`) i la verificació de clics (`verify`) només impliquen càlculs d'estat de BLAKE3 i WyRand, sense necessitat de codificar ni descodificar el búfer de píxels
- Wasm-GC i el backend natiu produeixen, amb la mateixa configuració, valor de sal i llavor, posicions d'encert idèntiques coordenada a coordenada
