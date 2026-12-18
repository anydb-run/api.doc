Berdasarkan Apple M2 Max (ARM64) dan AMD Ryzen AI Max+ 395 (x86_64), pada saiz kanvas lalai, bandingkan daya pemprosesan penjanaan, paparan dan pengesahan `@captcha` (Native C/SIMD dan Wasm-GC) serta Rust [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify):

![Perbandingan daya pemprosesan MoonBit captcha dan Rust captcha_verify](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- Aliran penjanaan penuh mengukur masa paparan zarah dan pengekodan WebP dinamik secara berasingan; backend Native mengaktifkan fasa zarah tatasusunan struktur, lukisan cahaya langit NEON / AVX2 dan perantapan tompok cahaya tanpa cabang
- Penurunan koordinat petua (`targets`) dan pengesahan klik (`verify`) hanya melibatkan pengiraan status BLAKE3 dan WyRand, tanpa memerlukan pengekodan atau penyahkodan penimbal piksel
- Wasm-GC dan Native menghasilkan kedudukan padanan yang seragam bagi setiap koordinat di bawah konfigurasi, nilai garam dan benih yang sama
