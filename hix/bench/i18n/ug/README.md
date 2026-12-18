# hix/bench

`hix` RPC رامكىسىنىڭ مىكرو ئۆلچەملىك سېلىشتۇرما ۋە ئۇچتىن-ئۇچقا تەڭشەش ئۈنۈم سىناق توپلىمى؛ بۇ توپلام سىملىق پروتوكول كودلاش-كودىنى ئېچىش، Cookie كودلاش ۋە مۇلازىمەتچى تەرەپتىكى قوشۇمچە سوراق تارقىتىشنى ئۆز ئىچىگە ئالىدۇ ھەمدە Rust ئەسلى `hix` پايدىلىنىش ئەمەلىيلىتىشى بىلەن سېلىشتۇرۇلىدۇ.

ئاساسىي تەركىبلىرىنى [hix/core](https://github.com/anydb-run/api/tree/main/hix/core)، [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) ۋە [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) دىن كۆرۈڭ.

## ئىجرا قىلىش ئۇسۇلى

Native ياكى Wasm-GC ئاستىدا release ئۆلچەملىك سېلىشتۇرمىسىنى ئىجرا قىلىڭ:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Native، Wasm-GC ۋە Rust سېلىشتۇرۇش گۇرۇپپىسىنىڭ پۈتكۈل ئۆلچەملىك سېلىشتۇرمىلىرىنى ئىجرا قىلىپ خۇلاسە چىقىرىڭ:

```bash
bun ./hix/bench/script/run.js
```

## باھالاش تۈرلىرى

- `frame_encode_16` / `frame_encode_into_16`: توپلاملىق ئىنكاس رامكىلىرىنى ئايرىم كودلاش ۋە بوفېرنى قايتا ئىشلىتىپ كودلاش
- `frame_decode_16` / `frame_decode_view_16`: توپلاملىق ئىنكاس رامكىلىرىنى پۈتۈنلەي كودىنى ئېچىش ۋە نۆل كۆچۈرۈش كۆرۈنۈشى ئارقىلىق ئايلىنىپ چىقىش
- `call_li_roundtrip_8`: `CallLi` توپلاملىق سوراقلىرىنىڭ `icode` كودلاش-كودىنى ئېچىش ۋە پارامېتىر تەكشۈرۈش ئالما-ئۆزى مۇساپىسى
- `b64url_roundtrip_64`: ئۈسكۈنە Cookie سىنىڭ base64url كودلاش-كودىنى ئېچىش ئۆتكۈزۈش ئىقتىدارى
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`: بىر قېتىملىق بىرلىك چاقىرىش، قوشۇمچە توپلاملىق چاقىرىش ۋە مۇلازىمەتچى تەرەپتىكى ئېقىملىق يوللاشنىڭ ئۇچتىن-ئۇچقا تەڭشەش ئىقتىدارى
- `cookie_i_existing`: `CookieI` ئوتتۇرا يازمىسىنى ئورنىتىپ، قانۇنلۇق ئۈسكۈنە Cookie سىنى ئېلىپ يۈرگەن پۈتكۈل RPC زەنجىرىنىڭ ۋاقىت سەرپىياتى
