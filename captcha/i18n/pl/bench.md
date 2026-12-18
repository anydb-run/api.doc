Na podstawie Apple M2 Max (ARM64) i AMD Ryzen AI Max+ 395 (x86_64) porównano przepustowość generowania, renderowania i weryfikacji `@captcha` (Native C/SIMD oraz Wasm-GC) i Rust [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify) przy domyślnym rozmiarze płótna:

![Porównanie przepustowości MoonBit captcha i Rust captcha_verify](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- W całym procesie generowania osobno zmierzono czas renderowania cząstek oraz kodowania dynamicznego WebP; w backendzie Native włączono fazowanie cząstek za pomocą tablic struktur, oświetlenie otoczenia NEON / AVX2 oraz aliasing plamek światła bez rozgałęzień
- Wyprowadzanie współrzędnych podpowiedzi (`targets`) oraz weryfikacja kliknięcia (`verify`) obejmują jedynie obliczenia stanu BLAKE3 i WyRand, bez konieczności kodowania lub dekodowania bufora pikseli
- Wasm-GC i Native przy identycznej konfiguracji, soli i ziarnie generują spójne pozycje trafień dla każdej współrzędnej
