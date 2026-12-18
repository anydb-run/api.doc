# captcha/bench

Kompletny zestaw testów wydajności end-to-end dla generowania CAPTCHA z dynamicznymi cząsteczkami, renderowania cząsteczek, kodowania animacji WebP oraz weryfikacji kliknięć.

Główne biblioteki znajdują się w [captcha](https://github.com/anydb-run/api/tree/main/captcha), a wskaźniki porównawcze opisano w rozdziale dotyczącym oceny wydajności w dokumentacji głównych bibliotek.

## Sposób uruchamiania

Uruchomienie testów wydajności end-to-end dla wersji Native i Wasm-GC:

```bash
./native.release.js captcha/bench
./wasm.gc.release.js captcha/bench
```

Uruchomienie porównawczych testów wydajności end-to-end dla MoonBit i Rust oraz wygenerowanie wyników:

```bash
bun ./captcha/bench/script/run.js
```

Analiza gorących funkcji za pomocą narzędzi do próbkowania i deasemblacji:

```bash
./tool/prof.js captcha/bench
./tool/wat.js captcha/bench
```

## Zakres oceny

- Pełne generowanie wyzwania: całkowity czas obejmujący planowanie układu, interpolację światła nieba, renderowanie cząsteczek oraz kodowanie animacji WebP
- Tylko renderowanie cząsteczek: izolowany pomiar czasu układu `targets` oraz kompozycji cząsteczek i tła w każdej klatce
- Tylko wyprowadzanie celów: ocena czasu generowania współrzędnych wyłącznie za pomocą BLAKE3 i WyRand
- Weryfikacja kliknięcia: ocena zużycia pamięci oraz czasu weryfikacji trafienia w obszar kołowy
