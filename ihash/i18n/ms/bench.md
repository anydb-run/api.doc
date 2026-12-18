Berdasarkan Apple M2 Max (ARM64 / ARMv8 Crypto) dan AMD Ryzen AI Max+ 395 (x86_64 / AVX-512 VAES + AES-NI), bandingkan daya pemprosesan `@ihash` dengan Rust [ihash](https://github.com/u220/ihash) serta pustaka standard MoonBit `@builtin.Hasher` bagi mesej pelbagai saiz dan pengisian aliran kunci CTR:

![Perbandingan daya pemprosesan MoonBit ihash, Rust ihash dan pustaka standard](https://x-0.kdns.fr/I4uIvO08D4440cXCjesy9TgTYmlk9KQHWB1oMiPtF6g)

- Julat mesej pendek (`hash_16b` hingga `hash_256b`): menumpukan pada pengukuran overhed tetap bagi konvensyen panggilan, penyediaan rangka tindanan dan lipatan AES satu pusingan
- Julat mesej sederhana hingga besar (`hash_1k` hingga `hash_1m`): sasaran Native memanfaatkan had maksimum lebar jalur capaian memori dan penyahkodan melalui pemipetan selari arahan perkakasan berbilang saluran untuk melipat blok input
- `stream_1m`: menilai daya pemprosesan output `Stream::fill` semasa menjana aliran kunci AES-CTR secara berkelompok menggunakan arahan perkakasan
- Sasaran Wasm-GC melaksanakan AES T-Table tanpa pengagihan timbunan, bagi memastikan ketekalan bit dengan pelaksanaan rujukan Native dan Rust
