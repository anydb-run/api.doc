# hix/bench

Microbenchmark and end-to-end scheduling performance test suite for the `hix` RPC framework, covering wire protocol encoding/decoding, cookie encoding, and server-side concurrent request dispatch, with comparisons against the native Rust `hix` reference implementation.

See [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire), and [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) for core components.

## How to Run

Run release benchmarks under Native or Wasm-GC:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Run the full benchmark suite for Native, Wasm-GC, and the Rust control group, and print a summary:

```bash
bun ./hix/bench/script/run.js
```

## Benchmark Items

- `frame_encode_16` / `frame_encode_into_16`: standalone encoding of batch response frames vs. buffer-reuse encoding
- `frame_decode_16` / `frame_decode_view_16`: full decoding of batch response frames vs. zero-copy view iteration
- `call_li_roundtrip_8`: round-trip `icode` encoding/decoding and parameter validation for `CallLi` batch requests
- `b64url_roundtrip_64`: base64url encode/decode throughput for device cookies
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`: end-to-end scheduling for single unary calls, concurrent batch calls, and server-side streaming pushes
- `cookie_i_existing`: full RPC round-trip latency with the `CookieI` middleware mounted and a valid device cookie attached
