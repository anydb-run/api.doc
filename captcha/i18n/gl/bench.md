Baseándose en Apple M2 Max (ARM64) e AMD Ryzen AI Max+ 395 (x86_64), compárase o rendemento de xeración, renderizado e verificación de `@captcha` (C nativo/SIMD e Wasm-GC) e de Rust [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify) co tamaño de cadro predeterminado:

![Comparación do rendemento entre MoonBit captcha e Rust captcha_verify](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- No fluxo completo de xeración, médece por separado o tempo de renderizado de partículas e de codificación WebP dinámica; o backend nativo activa a fase de partículas mediante arrays de estruturas, o debuxo de iluminación ambiental con NEON / AVX2 e a superposición de manchas de luz sen ramificacións
- A inferencia de coordenadas (`targets`) e a verificación de clics (`verify`) só implican o cálculo dos estados de BLAKE3 e WyRand, sen necesidade de codificar nin decodificar o búfer de píxeles
- Wasm-GC e a versión nativa producen, coa mesma configuración, sal e semente, posicións de acerto idénticas para cada coordenada
