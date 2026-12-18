Na podlagi Apple M2 Max (ARM64) in AMD Ryzen AI Max+ 395 (x86_64) primerjamo pri privzeti velikosti platna pretočnost ustvarjanja, upodabljanja in preverjanja za `@captcha` (Native C/SIMD in Wasm-GC) ter Rust [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify):

![Primerjava pretočnosti med MoonBit captcha in Rust captcha_verify](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- V celotnem postopku ustvarjanja ločeno izmerimo trajanje upodabljanja delcev in dinamičnega kodiranja WebP; v zaledju Native so omogočene fazne obdelave delcev z nizom struktur, risanje osvetlitve z NEON / AVX2 ter mešanje svetlobnih madežev brez vejitev
- Izpeljava koordinat namigov (`targets`) in preverjanje klikov (`verify`) obsega zgolj izračun stanj BLAKE3 in WyRand, brez kodiranja ali dekodiranja slikovnega pomnilnika
- Wasm-GC in Native pri enaki konfiguraciji, soli in semenu ustvarita identične položaje zadetkov na vsaki koordinati
