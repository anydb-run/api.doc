Apple M2 Max (ARM64) və AMD Ryzen AI Max+ 395 (x86_64) əsasında, standart kənan ölçüsündə `@captcha` (Native C/SIMD və Wasm-GC) ilə Rust [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify) modullarının yaradılması, renderetmə və yoxlama məhsuldarlıqlarının müqayisəsi:

![MoonBit captcha ilə Rust captcha_verify məhsuldarlıqlarının müqayisəsi](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- Tam yaradılma prosesində zərrəcik renderetməsi və dinamik WebP kodlaşdırması üçün sərf olunan vaxt ayrıca hesablanır; Native backend-də struktur massivləri üzrə zərrəcik fazası, NEON / AVX2 göy işığı rəsmi və budaqsız işıq ləkəsi anti-aliasinqi aktivləşdirilir
- Koordinatların çıxarılması (`targets`) və kliklərin yoxlanılması (`verify`) yalnız BLAKE3 və WyRand vəziyyətlərinin hesablanmasını əhatə edir; piksel buferinin kodlaşdırılması və ya dekodlaşdırılması tələb olunmur
- Wasm-GC və Native eyni konfiqurasiya, duz və toxum dəyərləri altında hər bir koordinat üzrə eyni dəqiq yerləri hasil edir
