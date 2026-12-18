# zstd/core

Zstandard 帧头解析、压缩参数配置与错误定义基础库，纯 MoonBit 实现，不依赖原生 C 压缩库。

使协议层与中间件在 Native、Wasm-GC、Wasm 与 JS 目标下均可统一校验压缩配置、解析帧窗口元数据并处理异常。

## 使用示例

```moonbit
// 构建适配浏览器 RFC 9659 上限的流式 HTTP 压缩配置并校验
let cfg = @core.ZstdConfig::http_streaming(level=3)
cfg.validate(max_window_log=@core.HTTP_ZSTD_MAX_WINDOW_LOG)

// 计算单次压缩所需的最大输出缓冲区容量
let max_dst = @core.compress_bound(4096)

// 解析 Zstandard 帧头元数据，检查声明窗口与内容长度
let hdr = @core.parse_frame_header(frame_bytes)
if hdr.window_size > @core.HTTP_ZSTD_MAX_WINDOW_BYTES.to_int64() {
  abort("窗口超出浏览器限制")
}
```

## 接口说明

### 配置与预设

- `ZstdConfig`：压缩参数结构体，包含 `level`、`window_log`、`checksum` 与 `content_size_flag`
- `ZstdConfig::default()`：默认配置，级别为 3，窗口对数为 20，启用帧内容长度标记
- `ZstdConfig::http_buffered(level?)`：适配 HTTP 整包响应的配置，限制窗口不超过 1 MiB
- `ZstdConfig::http_streaming(level?)`：适配 HTTP 流式响应的配置，使用 64 KiB 窗口
- `ZstdConfig::validate(max_window_log?)`：校验压缩级别、窗口对数范围及是否超出 `max_window_log`

### 帧头解析与边界计算

- `FrameHeader`：帧头解析结果，包含 `window_size`、`content_size`、`has_checksum`、`single_segment`、`header_len` 与 `dict_id`
- `parse_frame_header(src)`：解析 `BytesView` 开头的 RFC 8878 帧头并返回 `FrameHeader`，畸形帧抛出 `ZstdError`
- `compress_bound(src_len)`：计算长度为 `src_len` 的输入单次压缩输出上界
- 协议常量：`ZSTD_MAGIC`、`ZSTD_MAGIC_SKIPPABLE_START`、`ZSTD_MAGIC_SKIPPABLE_MASK`、`MIN_WINDOW_LOG`、`MAX_WINDOW_LOG`、`MAX_BLOCK_SIZE`、`HTTP_ZSTD_MAX_WINDOW_LOG`、`HTTP_ZSTD_MAX_WINDOW_BYTES`、`HTTP_ZSTD_BUF_WINDOW_LOG`、`HTTP_ZSTD_STREAM_WINDOW_LOG`、`HTTP_ZSTD_DEFAULT_LEVEL`

### 错误类型

- `ZstdError`：包含 `InvalidConfig`、`DstTooSmall`、`CorruptData`、`WindowTooLarge`、`OutputTooLarge`、`ChecksumMismatch`、`UnsupportedFeature` 与 `InternalError`，提供 `message()` 方法

完整编解码实现见 [zstd](https://github.com/anydb-run/api/tree/main/zstd)，源码与测试见 [zstd/core](https://github.com/anydb-run/api/tree/main/zstd/core)。
