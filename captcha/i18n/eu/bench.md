Apple M2 Max (ARM64) eta AMD Ryzen AI Max+ 395 (x86_64) oinarriz, koadroaren tamaina lehenetsian, `@captcha` (C natiboa/SIMD eta Wasm-GC) eta Rust-eko [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify) tresnen sorrera, errendatze eta egiaztapeneko igorpen-tasera alderatu:

![MoonBit captcha eta Rust captcha_verify tresnen igorpen-tasaren alderaketa](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- Sorrera-prozesu osoan partikulen errendatzearen eta WebP dinamikoko kodetzearen iraupenak banaka zenbatu dira; atzealde natiboan egitura-arrayetako partikula-fasea, NEON / AVX2 bidezko zeru-argiaren marrazketa eta adarrik gabeko argi-puntuen superposizioa aktibatu dira
- Koordenatuen ondorioztatzeak (`targets`) eta klik bidezko egiaztapenak (`verify`) BLAKE3 eta WyRand-en egoera-kalkuluak besterik ez dute eskatzen; ez dago pixelezko buferrik kodetu edo deskodetu beharrik
- Wasm-GC eta atzealde natiboak, konfigurazio, gatz-balio eta hasieru berdinak erabiliz, koordenatu bakoitzean bat datozen ergite-posizioak sortzen dituzte
