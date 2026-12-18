Balstoties uz Apple M2 Max（ARM64）un AMD Ryzen AI Max+ 395（x86_64）, standarta audekla izmērā salīdzina `@captcha`（Native C/SIMD un Wasm-GC）un Rust [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify) caurlaides spēju ģenerēšanā, atveidošanā un verifikācijā:

![MoonBit captcha un Rust captcha_verify caurlaides spējas salīdzinājums](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- Pilnajā ģenerēšanas darbplūsa atsevišķi tiek uzskaitīti daļiņu atveidošanas un dinamiskās WebP kodēšanas laiki; Native backendā ir iespējoti struktūru masīva daļiņu fāze, NEON / AVX2 debess gaismas zīmēšana un bezzaru gaismas punktu sajaukšana
- Norādes koordinātu izvede（`targets`）un klikšķa verifikācija（`verify`）ietver tikai BLAKE3 un WyRand stāvokļa aprēķinus, nepietprasot pikseļu bufera kodēšanu vai dekodēšanu
- Wasm-GC un Native, izmantojot vienādu konfigurāciju, sāli un sēklu, rada katrā koordinātā identiskas trāpījuma pozīcijas
