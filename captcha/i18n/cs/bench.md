Na základě Apple M2 Max (ARM64) a AMD Ryzen AI Max+ 395 (x86_64) je při výchozí velikosti plátna porovnána propustnost generování, vykreslování a ověřování u `@captcha` (Native C/SIMD a Wasm-GC) i Rust [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify):

![Porovnání propustnosti MoonBit captcha a Rust captcha_verify](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- U celého procesu generování se samostatně zaznamenává doba vykreslování částic a kódování dynamického WebP; nativní backend využívá pole struktur pro fázi částic, vykreslování okolního světla pomocí NEON / AVX2 a bezvětvené překrývání světel
- Odvození souřadnic vodítka (`targets`) a ověření kliknutí (`verify`) zahrnují pouze výpočet stavu BLAKE3 a WyRand, bez kódování či dekódování pixelového bufferu
- Wasm-GC i Native za stejné konfigurace, soli a semene produkují pro každou souřadnici shodné pozice zásahů
