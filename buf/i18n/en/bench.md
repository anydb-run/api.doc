On Apple M2 Max (ARM64 / macOS) and AMD Ryzen AI Max+ 395 (x86_64 / Linux), comparing the read/write and framing throughput of `@buf.ByteBuf`, `@buf.ReadBuf`, and the official MoonBit standard library's `@buffer.Buffer` (`moonbitlang/core/buffer`) on Native and Wasm-GC release targets:

![Throughput comparison of MoonBit buf and the standard library buffer](https://x-0.kdns.fr/tn2p0Ne2moRR-vk992AdJAIZx3fncxyhVI8Qd8h1qGM)

- `push_u32_le_4k` and `push_u64_le_4k`: Write little-endian integers consecutively to measure the write overhead of the single-array growth strategy and inlined byte packing
- `push_bytes_64k` and `frame_mux_4k`: Overwrite large chunk appends, as well as header concatenation, placeholder handling, and in-place backfilling for the reused path of `patch_uint32_le`
- `push_utf8_4k`: The ASCII fast path bulk-copies encoded bytes directly, avoiding per-character scanning and repeated resizing
- `find_byte_4k` and `find_crlf_4k`: `ReadBuf` uses SWAR in-word byte masks to detect delimiters in parallel, reducing per-byte branching
