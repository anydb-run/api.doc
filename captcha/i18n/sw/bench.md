Kwa kutumia Apple M2 Max（ARM64）na AMD Ryzen AI Max+ 395（x86_64），chini ya ukubwa wa kawaida wa kanvasi, linganisha kiwango cha mtiririko cha `@captcha`（Native C/SIMD na Wasm-GC）na Rust [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify) katika kuzalisha, kuonyesha na kuthibitisha:

![Linganisho la kiwango cha mtiririko cha MoonBit captcha na Rust captcha_verify](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- Mchakato kamili wa uzalishaji unahesabu tofauti muda wa kuonyesha chembe na sakinisho la WebP inayobadilika; nyuma ya Native inawezesha awamu ya chembe katika mfululuo wa miundo, uchoro wa mwanga wa mbingu kwa NEON / AVX2, na kupangiliana kwa madoadoa ya mwanga bila matawi
- Kutafuta viwianishi vya maonyo（`targets`）na uthibitishaji wa kubonyeza（`verify`）huhusisha tu hesabu za hali za BLAKE3 na WyRand, bila kuhitaji kusakinisha wala kufasiri kasha la pikseli
- Wasm-GC na Native, chini ya usanidi, thamani ya chumvi na mbegu sawa, hutoa mahali pa kufika yanayolingana kila kwa kila viwianishi
