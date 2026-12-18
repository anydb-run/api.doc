Air Apple M2 Max (ARM64) agus AMD Ryzen AI Max+ 395 (x86_64), aig meud-clàra bunaiteach, coimeas a chur eadar toradh-gineadh, taisbeanaidh agus dearbhaidh `@captcha` (C Nàdarra/SIMD agus Wasm-GC) agus Rust [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify):

![Coimeas toradh MoonBit captcha agus Rust captcha_verify](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- Anns a' phròiseas gineadh iomlan, thèil ùine taisbeanaidh nam mìrean agus còdachadh WebP dinimigeach a chunntadh fa leth; air an t-siostam chùil Nàdarra, thèil ìre mìreann ann an structar-earrann, tarraing solas-saile NEON/AVX2 agus co-mheasgachadh spotan-solais gun sgaoilteachd a chur an gnìomh
- Tha co-dhùnadh co-chomharran comharrachaidh (`targets`) agus dearbhadh briogaidh (`verify`) dìreach a' gabhail a-steach àireamhachadh staid BLAKE3 agus WyRand, gun chòdachadh no dì-chòdachadh bhon bhùfar phicteilinn a bhith a dhìth
- Fo na h-aon rèiteachaidhean, salainn agus sìol, bidh Wasm-GC agus Nàdarra a' toirt a-mach suidheachaidhean buileachaidh a tha co-ionann aig gach co-chomharradh
