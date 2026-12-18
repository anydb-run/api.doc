Batay sa Apple M2 Max (ARM64 / macOS) at AMD Ryzen AI Max+ 395 (x86_64 / Linux), ihambing ang throughput sa pagbasa, pagsulat, at encapsulation ng `@buf.ByteBuf`, `@buf.ReadBuf`, at ng opisyal na standard library ng MoonBit na `@buffer.Buffer` (`moonbitlang/core/buffer`) sa ilalim ng mga target na Native at Wasm-GC release:

![Paghahambing ng throughput ng MoonBit buf at standard library buffer](https://x-0.kdns.fr/tn2p0Ne2moRR-vk992AdJAIZx3fncxyhVI8Qd8h1qGM)

- `push_u32_le_4k` at `push_u64_le_4k`: sunud-sunod na pagsulat ng mga little-endian integer upang suriin ang diskarte sa pagpapalawak ng isang array at ang overhead sa pagsulat ng inline byte packing
- `push_bytes_64k` at `frame_mux_4k`: pagkakaklaw sa pagdaragdag ng malalaking slice, pati na rin ang muling paggamit ng pag-attach ng header, placeholder, at in-place backfill gamit ang `patch_uint32_le`
- `push_utf8_4k`: direktang pagkopya nang maramihan ng mga encoded byte sa pamamagitan ng mabilis na path para sa ASCII, upang maiwasan ang pag-scan sa bawat character at paulit-ulit na pagpapalawak
- `find_byte_4k` at `find_crlf_4k`: gumagamit ang `ReadBuf` ng SWAR word-internal byte mask para sa parallel na pagtuklas ng mga separator, na nagbabawas sa per-byte na branch check
