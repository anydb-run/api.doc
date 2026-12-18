Apple M2 Maxin (ARM64) ja AMD Ryzen AI Max+ 395:n (x86_64) pohjalta vertaillaan oletuskokoisella kankaalla `@captcha`:n (Native C/SIMD ja Wasm-GC) sekä Rustin [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify) tuotanto-, renderöinti- ja validointiläpäisyä:

![MoonBit-captchan ja Rustin captcha_verify:n läpäisyn vertailu](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- Koko tuotantoprosessissa mitataan erikseen hiukkasten renderöintiin ja dynaamiseen WebP-koodaukseen kulunut aika, Native-takapäässä käytetään struct-of-arrays-pohjaista hiukkasvaihetta, NEON-/AVX2-taivaanvalon piirtämistä sekä haarautumatonta valopilkun sekoitusta
- Koordinattien päättelemiseen (`targets`) ja napsautusten validointiin (`verify`) liittyy ainoastaan BLAKE3- ja WyRand-tilojen laskenta, joten pikselipuskureiden koodausta tai dekoodausta ei tarvita
- Wasm-GC ja Native tuottavat samalla konfiguraatiolla, suolalla ja siemenellä täsmälleen samat osumakoordinaatit
