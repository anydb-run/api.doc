Yn seiliedig ar Apple M2 Max（ARM64）a AMD Ryzen AI Max+ 395（x86_64），cymhariaeth trwyddiant cynhyrchu, dargludio a gwirio `@captcha`（Native C/SIMD a Wasm-GC）a Rust [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify) gyda maint canvas rhagosodedig：

![Cymhariaeth trwyddiant captcha MoonBit a Rust captcha_verify](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- Yn y broses gynhyrchu llawn, cyfrifir ar wahân amser dargludio gronynnau ac amser codio WebP dinamaidd; mae'r cefndir Native yn galluogi cyfnodau gronynnau ar ffurf array strwythurau, paentio golau nefol NEON / AVX2, ac ymylu pelydrau golau di-fyngell
- Dim ond deilliad cyfesurynnau arwydd（`targets`）a gwirio clic（`verify`）sy'n cynnwys cyfrifo cyflwr BLAKE3 a WyRand, heb fod angen codio na dadgodio byfferi picsel
- Mae Wasm-GC a Native, o dan yr un gosodiadau, halwyn a had, yn cynhyrchu safleoedd taro sy'n gyson fesul cyfesuryn
