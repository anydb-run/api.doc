# zstd/bench

Zstandard 压缩与解压性能基准套件，在多种典型 HTTP/RPC 载荷语料与压缩级别下测量 [zstd](https://github.com/anydb-run/api/tree/main/zstd) 的压缩率与 Native 吞吐量。

运行前自动校验每次压缩/解压往返字节一致性，并在输出 JSON 中附带检测到的 CPU 指令集特性（`@zstd.cpu_features()`）。

## 运行方式

本基准仅支持 Native 目标，运行 release 评测输出压缩率与吞吐指标：

```bash
moon run --release --target native zstd/bench
```

## 评测语料与维度

分别在压缩级别 `1`、`3` 与 `6` 下测试 `Compressor::compress_into` 与 `Decompressor::decompress_into`（使用 `ZstdConfig::http_buffered` 配置）：

- `json_64k` / `json_1m`：结构化 JSON 接口响应载荷
- `html_256k`：高冗余度 HTML 页面片段
- `rpc_256k`：模拟二进制 RPC 帧混合载荷
- `rand_128k`：不可压缩的伪随机字节流，用于衡量高熵回退开销
