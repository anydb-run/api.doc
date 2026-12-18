基于 Apple M2 Max（ARM64 / macOS）与 AMD Ryzen AI Max+ 395（x86_64 / Linux），在 Native 与 Wasm-GC release 目标下对比 `@buf.ByteBuf`、`@buf.ReadBuf` 与 MoonBit 官方标准库 `@buffer.Buffer`（`moonbitlang/core/buffer`）的读写与封装吞吐：

![MoonBit buf 与标准库 buffer 吞吐对比](https://x-0.kdns.fr/tn2p0Ne2moRR-vk992AdJAIZx3fncxyhVI8Qd8h1qGM)

- `push_u32_le_4k` 与 `push_u64_le_4k`：连续写入小端整型，检验单数组扩容策略与内联字节打包的写入开销
- `push_bytes_64k` 与 `frame_mux_4k`：覆盖大块切片追加，以及头部拼接、占位与原位回填 `patch_uint32_le` 的复用路径
- `push_utf8_4k`：ASCII 快速通道直接批量拷贝编码字节，避免逐字符扫描与重复扩容
- `find_byte_4k` 与 `find_crlf_4k`：`ReadBuf` 采用 SWAR 字内字节掩码并行探测分隔符，减少逐字节分支判断
