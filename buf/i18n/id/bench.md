Berdasarkan Apple M2 Max (ARM64 / macOS) dan AMD Ryzen AI Max+ 395 (x86_64 / Linux), membandingkan throughput baca-tulis dan enkapsulasi `@buf.ByteBuf`, `@buf.ReadBuf`, serta pustaka standar resmi MoonBit `@buffer.Buffer` (`moonbitlang/core/buffer`) di bawah target Native dan Wasm-GC release:

![Perbandingan throughput buf MoonBit dan buffer pustaka standar](https://x-0.kdns.fr/tn2p0Ne2moRR-vk992AdJAIZx3fncxyhVI8Qd8h1qGM)

- `push_u32_le_4k` dan `push_u64_le_4k`: penulisan berurutan integer little-endian, menguji strategi ekspansi array tunggal serta overhead penulisan dari pengemasan byte secara inline
- `push_bytes_64k` dan `frame_mux_4k`: mencakup penambahan slice berukuran besar, serta jalur penggunaan ulang untuk penyambungan header, placeholder, dan penulisan ulang di tempat dengan `patch_uint32_le`
- `push_utf8_4k`: jalur cepat ASCII yang langsung menyalin batch byte terenkodisasi secara massal, menghindari pemindaian per karakter dan ekspansi berulang
- `find_byte_4k` dan `find_crlf_4k`: `ReadBuf` menggunakan SWAR dengan mask byte dalam word untuk mendeteksi pemisah secara paralel, sehingga mengurangi percabangan pemeriksaan per byte
