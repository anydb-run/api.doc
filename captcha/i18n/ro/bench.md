Pe baza Apple M2 Max (ARM64) și AMD Ryzen AI Max+ 395 (x86_64), se compară, la dimensiunea implicită a pânzei, debitul de generare, randare și verificare al `@captcha` (C nativ/SIMD și Wasm-GC) și al Rust [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify):

![Comparația debitului dintre MoonBit captcha și Rust captcha_verify](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- Întregul proces de generare măsoară separat timpul de randare a particulelor și de codare WebP dinamică; backend-ul nativ activează faza particulelor ca tabel de structuri, desenarea iluminării ambientale cu NEON / AVX2 și suprapunerea fără ramificații a petelor de lumină
- Derivarea coordonatelor de indicare (`targets`) și verificarea clicului (`verify`) implică doar calculul stărilor BLAKE3 și WyRand, fără a necesita codarea sau decodarea bufferului de pixeli
- Wasm-GC și backend-ul nativ produc, în aceeași configurație, cu aceeași sare și aceeași sămânță, poziții de lovire identice la nivel de coordonată
