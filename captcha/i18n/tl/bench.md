Batay sa Apple M2 Max (ARM64) at AMD Ryzen AI Max+ 395 (x86_64), ihambing sa default na sukat ng canvas ang throughput ng pagbuo, pag-render, at pag-verify ng `@captcha` (Native C/SIMD at Wasm-GC) at ng Rust [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify):

![Paghahambing ng throughput ng MoonBit captcha at Rust captcha_verify](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- Sa kumpletong proseso ng pagbuo, hiwalay na sukatin ang oras ng particle rendering at dynamic na WebP encoding; sa Native backend, i-enable ang struct-array particle phase, NEON / AVX2 skylight rendering, at branchless light-spot aliasing
- Ang pagkuha ng coordinate ng hint (`targets`) at pag-verify ng pag-click (`verify`) ay kinabibilangan lamang ng state computation para sa BLAKE3 at WyRand, at hindi nangangailangan ng pag-encode o pag-decode ng pixel buffer
- Ang Wasm-GC at Native ay naglalabas ng magkatugma sa bawat coordinate na hit position sa ilalim ng parehong configuration, salt, at seed
