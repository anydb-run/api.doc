# buf/bench

高性能位元組緩衝區與零拷貝掃描基準套件，將 [buf](https://github.com/anydb-run/api/tree/main/buf)（`ByteBuf` 與 `ReadBuf`）與標準庫 `@buffer.Buffer`、`BytesView` 及標量解析實現進行對比。

## 運行方式

在 Native 或 Wasm-GC 下運行 release 基準：

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

通過基準腳本運行並輸出對比圖表或剖析熱點：

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## 評測項目

- `push_u32_le_4k` / `push_u64_le_4k`：批量寫入小端序 32 位與 64 位無符號整數
- `push_bytes_64k` / `push_utf8_4k`：大塊位元組切片追加與 ASCII/UTF-8 字串編碼寫入
- `frame_mux_4k`：帶長度回填（`patch_uint32_le`）的多幀二進制封包複用寫入
- `find_byte_4k` / `find_crlf_4k`：`ReadBuf` 單位元組（`\n`）與換行符（`\r\n`）高速掃描
- `parse_i64_64x18`：`ReadBuf::parse_ascii_int64` 批量解析 ASCII 十進制整數
