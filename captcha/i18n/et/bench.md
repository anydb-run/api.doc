Apple M2 Maxi (ARM64) ja AMD Ryzen AI Max+ 395 (x86_64) põhjal võrreldakse vaikimisi jooniselaua suuruse korral `@captcha` (Native C/SIMD ja Wasm-GC) ning Rusti [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify) genereerimise, esitamise ja kontrollimise läbilaskevõimet:

![MoonBit captcha ja Rust captcha_verify läbilaskevõime võrdlus](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- Terve genereerimise protsessi käigus mõõdetakse eraldi osakeste esitamise ja dünaamilise WebP kodeerimise kestust; Native tagaotsas on kasutusel struktuurimassiivi osakeste faas, NEON / AVX2 taevavalguse joonistamine ning harudeta helenduspunktide ülekattumine
- Viited koordinaatide tuletamine (`targets`) ja klõpsu kontrollimine (`verify`) hõlmavad üksnes BLAKE3 ja WyRand oleku arvutusi, pikslipuhvrit ei kodeerita ega dekodeerita
- Wasm-GC ja Native toodavad sama seadistuse, soola ja seemne korral koordinaatide kaupa ühtseid tabamiskohti
