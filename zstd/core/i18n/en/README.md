# zstd/core

Zstandard frame header parsing, compression parameter configuration, and error definition foundation library, implemented entirely in MoonBit without relying on native C compression libraries.

Enables the protocol layer and middleware to uniformly validate compression configurations, parse frame window metadata, and handle exceptions across Native, Wasm-GC, Wasm, and JS targets.

## Usage example

```moonbit
// Build and validate a streaming HTTP compression configuration adapted to the browser RFC 9659 limit
let cfg = @core.ZstdConfig::http_streaming(level=3)
cfg.validate(max_window_log=@core.HTTP_ZSTD_MAX_WINDOW_LOG)

// Calculate the maximum output buffer capacity required for a single compression operation
let max_dst = @core.compress_bound(4096)

// Parse Zstandard frame header metadata and check the declared window and content length
let hdr = @core.parse_frame_header(frame_bytes)
if hdr.window_size > @core.HTTP_ZSTD_MAX_WINDOW_BYTES.to_int64() {
  abort("Window exceeds browser limits")
}
```

## Interface documentation

### Configurations and presets

- `ZstdConfig`: A compression parameter structure containing `level`, `window_log`, `checksum`, and `content_size_flag`
- `ZstdConfig::default()`: Default configuration with level 3, window log 20, and content length flag enabled
- `ZstdConfig::http_buffered(level?)`: Configuration for HTTP full-response buffering, limiting the window to no more than 1 MiB
- `ZstdConfig::http_streaming(level?)`: Configuration for HTTP streaming responses, using a 64 KiB window
- `ZstdConfig::validate(max_window_log?)`: Validates the compression level, window log range, and whether it exceeds `max_window_log`

### Frame header parsing and boundary calculations

- `FrameHeader`: Frame header parsing result containing `window_size`, `content_size`, `has_checksum`, `single_segment`, `header_len`, and `dict_id`
- `parse_frame_header(src)`: Parses an RFC 8878 frame header at the start of a `BytesView` and returns a `FrameHeader`; malformed frames throw `ZstdError`
- `compress_bound(src_len)`: Calculates the upper bound of the output for a single compression operation on input of length `src_len`
- Protocol constants: `ZSTD_MAGIC`, `ZSTD_MAGIC_SKIPPABLE_START`, `ZSTD_MAGIC_SKIPPABLE_MASK`, `MIN_WINDOW_LOG`, `MAX_WINDOW_LOG`, `MAX_BLOCK_SIZE`, `HTTP_ZSTD_MAX_WINDOW_LOG`, `HTTP_ZSTD_MAX_WINDOW_BYTES`, `HTTP_ZSTD_BUF_WINDOW_LOG`, `HTTP_ZSTD_STREAM_WINDOW_LOG`, `HTTP_ZSTD_DEFAULT_LEVEL`

### Error types

- `ZstdError`: Includes `InvalidConfig`, `DstTooSmall`, `CorruptData`, `WindowTooLarge`, `OutputTooLarge`, `ChecksumMismatch`, `UnsupportedFeature`, and `InternalError`; provides a `message()` method

See [zstd](https://github.com/anydb-run/api/tree/main/zstd) for the full encoding/decoding implementation; source code and tests are in [zstd/core](https://github.com/anydb-run/api/tree/main/zstd/core).
