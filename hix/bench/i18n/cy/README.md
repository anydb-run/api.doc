# hix/bench

Pecyn profion perfformiad profion micro a dosbarthu pen i ben ar gyfer fframwaith RPC `hix`, sy'n cwmpasu cyfaddawdu a dadgyfaddawdu protocol llinell, cyfaddawdu Cwci a dosbarthu gofynion cyfochrog ar y gweinydd, ynghyd â chymhariaeth â'r gweithrediad cyfeirio `hix` brodorol Rust.

Gweler [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) a [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) am y prif gydrannau.

## Sut i redeg

Rhedeg y profion arferion rhyddhau dan Native neu Wasm-GC:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Rhedeg y set gyflawn o brofion arferion Native, Wasm-GC a'r grŵp rheoli Rust, a chynhyrchu crynodeb:

```bash
bun ./hix/bench/script/run.js
```

## Eitemau gwerthuso

- `frame_encode_16` / `frame_encode_into_16`: cyfaddawdu fframiau ymateb swmpol yn annibynnol a chyfaddawdu gan aildefnyddio byffer
- `frame_decode_16` / `frame_decode_view_16`: dadgyfaddawdu holl fframiau ymateb swmpol a thrin golwg heb gopïo
- `call_li_roundtrip_8`: cyfaddawdu a dadgyfaddawdu `icode` gofynion swmpol `CallLi` a chroesbrawf dilysu paramedrau
- `b64url_roundtrip_64`: trawsnewid base64url a thrafnidiaeth Cwci dyfais
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`: dosbarthu pen i ben ar gyfer galwad unigol unigol, galwadau swmpol cyfochrog a thrawsgludo llif ar y gweinydd
- `cookie_i_existing`: amser cyfan y llwybr RPC gyda'r meddalwedd canol `CookieI` wedi'i fowntio a Cwci dyfais dilys
