Berbasis pada Apple M2 Max (ARM64 / ARMv8 Crypto) dan AMD Ryzen AI Max+ 395 (x86_64 / AVX-512 VAES + AES-NI), membandingkan throughput `@ihash`, Rust [ihash](https://github.com/u220/ihash), serta pustaka standar MoonBit `@builtin.Hasher` pada pesan multi-ukuran dan pengisian aliran kunci CTR:

![Perbandingan throughput MoonBit ihash, Rust ihash, dan pustaka standar](https://x-0.kdns.fr/I4uIvO08D4440cXCjesy9TgTYmlk9KQHWB1oMiPtF6g)

- Rentang pesan pendek (`hash_16b` hingga `hash_256b`): fokus mengukur overhead tetap dari konvensi pemanggilan, persiapan frame tumpukan, dan pelipatan AES satu putaran
- Rentang pesan sedang hingga besar (`hash_1k` hingga `hash_1m`): target Native melipat blok masukan secara paralel melalui pipelining instruksi perangkat keras multi-saluran, memaksimalkan batas bandwidth akses memori dan dekode
- `stream_1m`: mengevaluasi throughput keluaran `Stream::fill` saat menghasilkan aliran kunci AES-CTR secara massal melalui instruksi perangkat keras
- Target Wasm-GC menjalankan implementasi AES T-Table tanpa alokasi heap, memastikan konsistensi bit-per-bit dengan implementasi referensi Native dan Rust
