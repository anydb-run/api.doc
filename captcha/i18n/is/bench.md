Þetta er samanburður á afkastagetu (gerð, framsetning og sannprófun) `@captcha` (Native C/SIMD og Wasm-GC) og Rust [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify) byggð á Apple M2 Max (ARM64) og AMD Ryzen AI Max+ 395 (x86_64), við sjálfgefna stærð teikniborðsins:

![Samanburður á afkastagetu MoonBit captcha og Rust captcha_verify](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- Í heildargerðarferlinu eru tímar agnaframsetningar og kvikrar WebP-rófunnar taldir hver fyrir sig; Native-bakendan notar agnaskeið með stöflum af skipulögðum gögnum, NEON / AVX2-himaljósmyndun og greinalausa samþættingu ljóspunkta.
- Leiðslu vísbendingarnyta (`targets`) og klefprófun (`verify`) felast aðeins í ástandsútreikningum BLAKE3 og WyRand og krefjast hvorki námunar né afnámunar pixlaminningar.
- Wasm-GC og Native framleiða, við sömu stillingar, seltu og fræ, sömu höggstaðsetningar hnit fyrir hnit.
