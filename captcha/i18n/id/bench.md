Berdasarkan Apple M2 Max (ARM64) dan AMD Ryzen AI Max+ 395 (x86_64), bandingkan throughput pembuatan, rendering, dan verifikasi `@captcha` (C/SIMD Native dan Wasm-GC) serta Rust [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify) pada ukuran kanvas default:

![Perbandingan throughput MoonBit captcha dan Rust captcha_verify](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- Alur pembuatan lengkapnya mencatat waktu rendering partikel dan pengodean WebP dinamis secara terpisah; backend Native mengaktifkan fase partikel berupa array struct, penggambaran cahaya langit dengan NEON / AVX2, serta antialiasing bintik cahaya tanpa percabangan
- Penurunan koordinat petunjuk (`targets`) dan verifikasi klik (`verify`) hanya melibatkan komputasi status BLAKE3 dan WyRand, tanpa perlu mengodekan atau mendekode buffer piksel
- Wasm-GC dan Native menghasilkan posisi hit yang identik per koordinat dengan konfigurasi, salt, dan seed yang sama
