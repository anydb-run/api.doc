# zstd

A Zstandard compression and decompression library for Native targets, built on [zstd/core](https://github.com/anydb-run/api/tree/main/zstd/core), providing one-shot buffer and incremental streaming encode/decode capabilities.

Supports immediate synchronous flushing for streaming HTTP transport, with built-in decompression window and output byte limit guards, and automatically enables hardware SIMD instruction set acceleration at runtime.

## Usage Examples

```moonbit
// One-shot compression and bounded decompression
let compressed = @zstd.compress(b"hello zstd!", level=3, checksum=true)
let plain = @zstd.decompress(
  compressed,
  max_window_log=@core.HTTP_ZSTD_MAX_WINDOW_LOG,
  max_output_bytes=1024 * 1024,
)

// Reuse a context for multiple compressions and decompressions to avoid repeatedly allocating internal hash tables
let comp = @zstd.Compressor::new(cfg=@core.ZstdConfig::http_buffered(level=3))
let decomp = @zstd.Decompressor::new()
let wire = comp.compress(payload)
let decoded = decomp.decompress(wire)

// Streaming compression with synchronous flush; each pushed data chunk immediately outputs a complete block
let sc = @zstd.StreamCompressor::new(cfg=@core.ZstdConfig::http_streaming())
let sd = @zstd.StreamDecompressor::new()
let chunk_wire = sc.push_flush(part1)
let out1 = sd.push(chunk_wire)
let tail_wire = sc.finish()
let out2 = sd.push(tail_wire)
sd.finish()
```

## API Reference

### Convenience Functions and Hardware Detection

- `compress(src, level?, window_log?, checksum?)`: Compresses the input slice in one shot and returns a newly allocated `Bytes`
- `decompress(src, max_window_log?, max_output_bytes?)`: Decompresses the input slice within the specified window and output byte limits; the default window limit follows browser RFC 9659 constraints
- `cpu_features()`: Returns the identifier of the currently active native SIMD instruction backend, e.g., `x86_64-avx512+bmi2`, `x86_64-avx2+bmi2`, `arm64-neon`, or `scalar`

### Reusable Compression and Decompression Contexts

- `Compressor::new(cfg?)` / `Compressor::reset(cfg?)`: Creates or resets a one-shot compression context
- `Compressor::compress(src)` / `Compressor::compress_into(src, dst, dst_offset?)`: Compresses data into a new `Bytes` or a caller-provided `FixedArray[Byte]`
- `Decompressor::new(max_window_log?, max_output_bytes?)` / `Decompressor::reset(max_window_log?, max_output_bytes?)`: Creates or resets a bounded decompression context
- `Decompressor::decompress(src)` / `Decompressor::decompress_into(src, dst, dst_offset?)`: Supports decompression of single-frame, unknown-length frames, and concatenated multi-frame data

### Streaming Compression and Decompression

- `StreamCompressor::new(cfg?)` / `StreamCompressor::reset(cfg?)`: Creates or resets a streaming compressor; defaults to `ZstdConfig::http_streaming()`
- `StreamCompressor::push(src)` / `StreamCompressor::flush()` / `StreamCompressor::push_flush(src)` / `StreamCompressor::finish()`: Incrementally writes data, synchronously flushes non-final blocks while preserving window history, and writes the end-of-frame tail
- `StreamDecompressor::new(max_window_log?, max_output_bytes?)` / `StreamDecompressor::reset(max_window_log?, max_output_bytes?)`: Creates or resets a streaming decompressor
- `StreamDecompressor::push(chunk)` / `StreamDecompressor::finish()`: Incrementally decompresses chunks and verifies frame integrity and the XXH64 checksum at stream end

Source code and tests: see [zstd](https://github.com/anydb-run/api/tree/main/zstd).
