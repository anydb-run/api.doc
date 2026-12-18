Berdasarkan Apple M2 Max (ARM64 / ARMv8 NEON) dan AMD Ryzen AI Max+ 395 (x86_64 / AVX-512F+BW + AVX2), membandingkan daya capai `@blake3` dengan `blake3` Rust rasmi dan [b3_tree](https://github.com/u220/b3_tree) bagi input berterusan, subpepohon bersegmen (`hash_blocks`) serta penggabungan nod induk (`merge_root`):

![Perbandingan daya capai MoonBit blake3 dengan Rust blake3 dan b3_tree](https://x-0.kdns.fr/ilJj_1HjSSNLbRQfhG_t2M7qvvQVeTb41cpkQTyBi6Q)

- Mesej pendek (`hash_64b` hingga `hash_1k`): laluan daftar skalar bagi segmen tunggal dimampatkan secara langsung, mengelakkan kependaman penjadualan dan pemuatan SIMD
- Berbilang segmen dan mesej besar (`hash_16k` hingga `hash_4m`): sasaran asli mengagihkan kernel pemampatan selari berbilang segmen ARMv8 NEON atau x86 AVX2 / AVX-512 semasa masa jalan berdasarkan ciri pemproses
- `hash_blocks_4m` dan `merge_root`: menilai daya capai pembahagian subpepohon Merkle mengikut saiz tetap serta penggabungan ringkasan akar secara berperingkat; outputnya kekal konsisten bait demi bait dengan spesifikasi `b3_tree`
- Sasaran Wasm-GC menjalankan laluan daftar skalar, sekali gus mengimbangi kebolehpindahan rentas platform dengan konsistensi output
