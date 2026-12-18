Basado en Apple M2 Max (ARM64) y AMD Ryzen AI Max+ 395 (x86_64), se compara el rendimiento de generación, renderizado y verificación de `@captcha` (C nativo/SIMD y Wasm-GC) y Rust [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify) con el tamaño de lienzo predeterminado:

![Comparación del rendimiento de MoonBit captcha y Rust captcha_verify](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- El flujo completo de generación contabiliza por separado los tiempos de renderizado de partículas y codificación dinámica de WebP; el backend nativo activa la fase de partículas mediante arreglos de estructuras, el trazado de luz ambiental con NEON / AVX2 y el aliasing de destellos sin ramificaciones
- La deducción de coordenadas de pista (`targets`) y la verificación de clics (`verify`) solo implican el cálculo de estados de BLAKE3 y WyRand, sin necesidad de codificar ni decodificar el búfer de píxeles
- Wasm-GC y la versión nativa producen, bajo la misma configuración, sal y semilla, posiciones de acierto idénticas coordenada a coordenada
