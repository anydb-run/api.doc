# zstd

面向 Native 目标的 Zstandard 压缩与解压库，基于 [zstd/core](https://github.com/anydb-run/api/tree/main/zstd/core) 提供一次性缓冲与增量流式编解码能力。

支持即时同步刷写以适配流式 HTTP 传输，内置解压窗口与输出字节上限防护，并在运行期自动启用硬件 SIMD 指令集加速。

## 使用示例

```moonbit
// 一次性压缩与有界解压
let compressed = @zstd.compress(b"hello zstd!", level=3, checksum=true)
let plain = @zstd.decompress(
  compressed,
  max_window_log=@core.HTTP_ZSTD_MAX_WINDOW_LOG,
  max_output_bytes=1024 * 1024,
)

// 复用上下文进行多次压缩与解压，避免重复分配内部哈希表
let comp = @zstd.Compressor::new(cfg=@core.ZstdConfig::http_buffered(level=3))
let decomp = @zstd.Decompressor::new()
let wire = comp.compress(payload)
let decoded = decomp.decompress(wire)

// 流式压缩与同步刷写，每推入一块数据即可立即输出完整块
let sc = @zstd.StreamCompressor::new(cfg=@core.ZstdConfig::http_streaming())
let sd = @zstd.StreamDecompressor::new()
let chunk_wire = sc.push_flush(part1)
let out1 = sd.push(chunk_wire)
let tail_wire = sc.finish()
let out2 = sd.push(tail_wire)
sd.finish()
```

## 接口说明

### 快捷函数与硬件探测

- `compress(src, level?, window_log?, checksum?)`：一次性压缩输入切片并返回新分配的 `Bytes`
- `decompress(src, max_window_log?, max_output_bytes?)`：在窗口与输出字节上限内解压输入切片，默认窗口上限遵循浏览器 RFC 9659 约束
- `cpu_features()`：返回当前生效的原生 SIMD 指令后端标识，如 `x86_64-avx512+bmi2`、`x86_64-avx2+bmi2`、`arm64-neon` 或 `scalar`

### 复用压缩与解压上下文

- `Compressor::new(cfg?)` / `Compressor::reset(cfg?)`：创建或重置一次性压缩上下文
- `Compressor::compress(src)` / `Compressor::compress_into(src, dst, dst_offset?)`：压缩数据到新 `Bytes` 或调用方提供的 `FixedArray[Byte]`
- `Decompressor::new(max_window_log?, max_output_bytes?)` / `Decompressor::reset(max_window_log?, max_output_bytes?)`：创建或重置有界解压上下文
- `Decompressor::decompress(src)` / `Decompressor::decompress_into(src, dst, dst_offset?)`：支持单帧、未知长度帧及多帧串联数据的解压

### 流式压缩与解压

- `StreamCompressor::new(cfg?)` / `StreamCompressor::reset(cfg?)`：创建或重置流式压缩器，默认使用 `ZstdConfig::http_streaming()`
- `StreamCompressor::push(src)` / `StreamCompressor::flush()` / `StreamCompressor::push_flush(src)` / `StreamCompressor::finish()`：增量写入数据、保留窗口历史同步刷出非末尾块，以及写入结束帧尾
- `StreamDecompressor::new(max_window_log?, max_output_bytes?)` / `StreamDecompressor::reset(max_window_log?, max_output_bytes?)`：创建或重置流式解压器
- `StreamDecompressor::push(chunk)` / `StreamDecompressor::finish()`：增量解压分块并在流结束时校验帧完整性与 XXH64 校验和

源码与测试见 [zstd](https://github.com/anydb-run/api/tree/main/zstd)。
