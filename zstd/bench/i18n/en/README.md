# zstd/bench

Zstandard compression and decompression performance benchmark suite that measures compression ratio and Native throughput of [zstd](https://github.com/anydb-run/api/tree/main/zstd) across various typical HTTP/RPC payload corpora and compression levels.

Automatically validates byte-level round-trip consistency for every compression/decompression cycle before running, and includes detected CPU instruction-set features in the output JSON (`@zstd.cpu_features()`).

## How to Run

This benchmark supports Native targets only. Run the release evaluation to output compression ratio and throughput metrics:

```bash
moon run --release --target native zstd/bench
```

## Benchmark Corpora and Dimensions

Tests `Compressor::compress_into` and `Decompressor::decompress_into` at compression levels `1`, `3`, and `6` respectively (using `ZstdConfig::http_buffered` configuration):

- `json_64k` / `json_1m`: Structured JSON API response payloads
- `html_256k`: Highly redundant HTML page snippets
- `rpc_256k`: Simulated binary RPC frame mixed payloads
- `rand_128k`: Incompressible pseudo-random byte stream, used to measure high-entropy fallback overhead
