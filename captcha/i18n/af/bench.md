Op grond van Apple M2 Max (ARM64) en AMD Ryzen AI Max+ 395 (x86_64) word die deurset van `@captcha` (Native C/SIMD en Wasm-GC) en Rust [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify) vir generering, weergawe en verifikasie onder die verstelde doekgrootte vergelyk:

![Vergelyking van deurset tussen MoonBit captcha en Rust captcha_verify](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- Die volledige genereringsproses meet onderskeidelik die tyd vir deeltjieweergawe en dinamiese WebP-kodering; die Native-agterkant skakel struktuurtabel-deeltjiefases, NEON/AVX2-hemelverligtingsteken en vertakkingsvrye ligkol-artefakvervaging in
- Die afleiding van teikenkoördinate (`targets`) en die verifikasie van klikke (`verify`) behels slegs die berekening van BLAKE3- en WyRand-toestande, sonder dat pikselbuffers gekodeer of ontkodeer hoef te word
- Wasm-GC en Native lewer onder dieselfde konfigurasie, soutwaarde en saad presies dieselfde trefposisies vir elke koördinaat
