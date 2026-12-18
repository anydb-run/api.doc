Auf Basis von Apple M2 Max (ARM64) und AMD Ryzen AI Max+ 395 (x86_64) wird bei Standard-Leinwandgröße der Durchsatz von `@captcha` (Native C/SIMD und Wasm-GC) sowie Rust [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify) für Generierung, Darstellung und Verifizierung verglichen:

![Durchsatzvergleich von MoonBit captcha und Rust captcha_verify](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- Im vollständigen Generierungsablauf werden die Zeiten für Partikeldarstellung und dynamische WebP-Kodierung separat erfasst; das Native-Backend nutzt SoA-Partikelphasen, NEON/AVX2-Himmellicht-Rasterung und branchenfreies Glanzlicht-Aliasing.
- Die Ableitung der Hinweiskoordinaten (`targets`) und die Klickverifizierung (`verify`) erfordern ausschließlich die Zustandsberechnung von BLAKE3 und WyRand – eine Kodierung oder Dekodierung des Pixelpuffers entfällt.
- Wasm-GC und Native liefern bei identischer Konfiguration, gleichem Salt und gleichem Seed für jede Koordinate übereinstimmende Trefferpositionen.
