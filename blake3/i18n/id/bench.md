Berdasarkan Apple M2 Max (ARM64 / ARMv8 NEON) dan AMD Ryzen AI Max+ 395 (x86_64 / AVX-512F+BW + AVX2), bandingkan throughput `@blake3` dengan `blake3` Rust resmi serta [b3_tree](https://github.com/u220/b3_tree) pada input berurutan, subpohon terbagi (`hash_blocks`), dan penggabungan simpul induk (`merge_root`):

![Perbandingan throughput MoonBit blake3 dengan Rust blake3 dan b3_tree](https://x-0.kdns.fr/ilJj_1HjSSNLbRQfhG_t2M7qvvQVeTb41cpkQTyBi6Q)

- Pesan pendek (`hash_64b` hingga `hash_1k`): jalur register skalar satu blok dikompresi langsung, menghindari latensi penjadwalan dan pemuatan SIMD
- Beberapa blok dan pesan besar (`hash_16k` hingga `hash_4m`): target Native mendistribusikan kernel kompresi paralel multi-blok ARMv8 NEON atau x86 AVX2 / AVX-512 sesuai kemampuan prosesor saat runtime
- `hash_blocks_4m` dan `merge_root`: mengevaluasi throughput pembagian subpohon Merkle berukuran tetap serta penggabungan inkremental ringkasan akar, dengan output tetap konsisten byte demi byte terhadap spesifikasi `b3_tree`
- Target Wasm-GC menjalankan jalur register skalar, menyeimbangkan portabilitas lintas platform dan konsistensi output
