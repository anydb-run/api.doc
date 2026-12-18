# buf/bench

高性能字节缓冲区与零拷贝扫描基准套件，将 [buf](https://github.com/anydb-run/api/tree/main/buf)（`ByteBuf` 与 `ReadBuf`）与标准库 `@buffer.Buffer`、`BytesView` 及标量解析实现进行对比。

## 运行方式

在 Native 或 Wasm-GC 下运行 release 基准：

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

通过基准脚本运行并输出对比图表或剖析热点：

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## 评测项目

- `push_u32_le_4k` / `push_u64_le_4k`：批量写入小端序 32 位与 64 位无符号整数
- `push_bytes_64k` / `push_utf8_4k`：大块字节切片追加与 ASCII/UTF-8 字符串编码写入
- `frame_mux_4k`：带长度回填（`patch_uint32_le`）的多帧二进制封包复用写入
- `find_byte_4k` / `find_crlf_4k`：`ReadBuf` 单字节（`\n`）与换行符（`\r\n`）高速扫描
- `parse_i64_64x18`：`ReadBuf::parse_ascii_int64` 批量解析 ASCII 十进制整数
