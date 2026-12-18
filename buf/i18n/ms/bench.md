Berdasarkan Apple M2 Max (ARM64 / macOS) dan AMD Ryzen AI Max+ 395 (x86_64 / Linux), bandingkan daya pemprosesan baca-tulis dan pembungkusan `@buf.ByteBuf`, `@buf.ReadBuf` serta pustaka standard rasmi MoonBit `@buffer.Buffer` (`moonbitlang/core/buffer`) di bawah sasaran Native dan Wasm-GC release:

![Perbandingan daya pemprosesan buf MoonBit dan buffer pustaka standard](https://x-0.kdns.fr/tn2p0Ne2moRR-vk992AdJAIZx3fncxyhVI8Qd8h1qGM)

- `push_u32_le_4k` dan `push_u64_le_4k`: menulis integer little-endian secara berterusan untuk menguji strategi pengembangan tatasusunan tunggal serta kos penulisan pembungkusan bait secara dalam talian
- `push_bytes_64k` dan `frame_mux_4k`: merangkumi penambahan hirisan data besar, serta laluan penggunaan semula penyambungan pengepala, pengekalan tempat dan penulisan semula di lokasi asal `patch_uint32_le`
- `push_utf8_4k`: saluran pantas ASCII menyalin bait pengekodan secara berkelompok terus, bagi mengelakkan imbasan aksara demi aksara dan pengembangan berulang
- `find_byte_4k` dan `find_crlf_4k`: `ReadBuf` menggunakan topeng bait dalam perkataan SWAR untuk mengesan pemisah secara selari, sekali gus mengurangkan penilaian cabang bagi setiap bait
