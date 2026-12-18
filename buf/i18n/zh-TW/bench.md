以 Apple M2 Max（ARM64 / macOS）與 AMD Ryzen AI Max+ 395（x86_64 / Linux）為基礎，在 Native 與 Wasm-GC release 目標下比較 `@buf.ByteBuf`、`@buf.ReadBuf` 與 MoonBit 官方標準庫 `@buffer.Buffer`（`moonbitlang/core/buffer`）的讀寫與封裝吞吐量：

![MoonBit buf 與標準庫 buffer 吞吐量比較](https://x-0.kdns.fr/tn2p0Ne2moRR-vk992AdJAIZx3fncxyhVI8Qd8h1qGM)

- `push_u32_le_4k` 與 `push_u64_le_4k`：連續寫入小端整數，驗證單一陣列擴容策略與內聯位元組封裝的寫入開銷
- `push_bytes_64k` 與 `frame_mux_4k`：涵蓋大塊切片追加，以及表頭拼接、佔位與原位回填 `patch_uint32_le` 的複用路徑
- `push_utf8_4k`：ASCII 快速通道直接批次拷貝編碼位元組，避免逐字元掃描與重複擴容
- `find_byte_4k` 與 `find_crlf_4k`：`ReadBuf` 採用 SWAR 字內位元組掩碼並行偵測分隔符，減少逐位元組分支判斷
