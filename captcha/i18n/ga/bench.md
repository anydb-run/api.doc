Agus Apple M2 Max (ARM64) agus AMD Ryzen AI Max+ 395 (x86_64) á gcur i gcomparáid, faoi mhéid réamhshocraithe an chláir, déantar trátháil giniúna, léirithe agus fíoraithe `@captcha` (C nádúrtha/SIMD agus Wasm-GC) agus Rust [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify) a thomhas:

![Comparáid idir trátháil MoonBit captcha agus Rust captcha_verify](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- Sa phróiseas giniúna iomlán, ríomhtar ar leith an t-am a thógann léiriú cáithníní agus códú dinimiciúil WebP; i gcomhchódú nádúrtha, gníomhachtaítear céim cháithníní ar bhuiséad struchtúir, péintéireacht solais néamha le NEON / AVX2, agus méascadh spotaí solais gan bhrainse
- Ní bhaineann díorthú comhordanáidí tuairiscithe (`targets`) ná fíorú cliceáil (`verify`) ach le ríomh staid BLAKE3 agus WyRand; níl gá bufr picteilíní a chóda ná a dhíchódú
- Faoi chumraíocht, salann agus síol chomhionann, táirgeann Wasm-GC agus an leagan nádúrtha suíomhanna buailte atá comhionann ag gach comhordanáid
