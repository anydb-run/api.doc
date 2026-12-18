Na temelju Apple M2 Max (ARM64) i AMD Ryzen AI Max+ 395 (x86_64), pri zadanoj veličini platna uspoređuje se propusnost generiranja, prikazivanja i provjere sustava `@captcha` (Native C/SIMD i Wasm-GC) te Rust [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify):

![Usporedba propusnosti MoonBit captcha i Rust captcha_verify](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- Cjeloviti postupak generiranja zasebno bilježi trajanja prikazivanja čestica i dinamičkog kodiranja WebP; u Native pozadinskom sustavu omogućeni su fazni prikaz čestica pomoću nizova struktura, crtanje ambijentalne svjetlosti putem NEON / AVX2 te bezgranalno miješanje odsjaja
- Izvođenje koordinata ciljeva (`targets`) i provjera klikova (`verify`) obuhvaćaju samo izračun stanja BLAKE3 i WyRand te ne zahtijevaju kodiranje ni dekodiranje pikseljskog međuspremnika
- Wasm-GC i Native pri istim postavkama, soli i sjemenki daju identične položaje pogotka za svaku koordinatu
