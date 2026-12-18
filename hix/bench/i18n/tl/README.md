# hix/bench

Microbenchmark at end-to-end scheduling performance test suite para sa `hix` RPC framework, na sumasaklaw sa line protocol encoding/decoding, Cookie encoding, at server-side concurrent request dispatch, at ikinukumpara sa Rust native `hix` reference implementation。

Makikita ang mga core component sa [hix/core](https://github.com/anydb-run/api/tree/main/hix/core)、[hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) at [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie)。

## Paraan ng Pagpapatupad

Patakbuhin ang release benchmark sa ilalim ng Native o Wasm-GC：

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Patakbuhin ang kumpletong benchmark set para sa Native, Wasm-GC, at Rust control group, at i-output ang summary：

```bash
bun ./hix/bench/script/run.js
```

## Mga Sinusuring Item

- `frame_encode_16` / `frame_encode_into_16`：independent encoding ng batch response frames at buffer-reuse encoding
- `frame_decode_16` / `frame_decode_view_16`：full decoding ng batch response frames at zero-copy view traversal
- `call_li_roundtrip_8`：`CallLi` batch request `icode` encoding/decoding at parameter validation round trip
- `b64url_roundtrip_64`：base64url encoding/decoding throughput para sa device Cookie
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`：end-to-end scheduling para sa single unary call, concurrent batch calls, at server-side streaming push
- `cookie_i_existing`：end-to-end latency ng kumpletong RPC chain na may nakakabit na `CookieI` middleware at valid na device Cookie
