Duke krahasuar Apple M2 Max (ARM64) me AMD Ryzen AI Max+ 395 (x86_64), në madhësinë parazgjedhëse të kanavacës, krahasojmë prodhimtarinë e gjenerimit, paraqitjes dhe verifikimit të `@captcha` (C nativ/SIMD dhe Wasm-GC) si dhe Rust [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify):

![Krahasimi i prodhimtarisë mes MoonBit captcha dhe Rust captcha_verify](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- Për procesin e plotë të gjenerimit, maten veçmas kohët e paraqitjes së grimcave dhe të kodimit dinamik të WebP; backend-i nativ aktivizon fazën e grimcave me vargje strukturash, vizatimin me dritë ambientale NEON/AVX2 dhe mbivendosjen pa degëzim të njollave të dritës
- Nxjerrja e koordinatave të treguesit (`targets`) dhe verifikimi i klikimit (`verify`) përfshijnë vetëm llogaritjen e gjendjeve të BLAKE3 dhe WyRand, pa nevojë për kodimin ose dekodimin e tamponit të pikselëve
- Wasm-GC dhe versioni nativ, me të njëjtat konfigurime, vlera kripeje dhe farë, prodhojnë pozicione goditjeje identike për çdo koordinatë
