# buf/bench

يۇقىرى ئىقتىدارلىق بايت بوفېرى ۋە نۆل كۆچۈرۈش سىكاننىرلاش ئۆلچەم سىناق توپلىمى؛ [buf](https://github.com/anydb-run/api/tree/main/buf)（`ByteBuf` ۋە `ReadBuf`）نى ئۆلچەملىك كىتابخانا `@buffer.Buffer`، `BytesView` ھەمدە سكالار تەھلىل ئەمەلگە ئاشۇرۇشلىرى بىلەن سېلىشتۇرىدۇ.

## ئىجرا قىلىش ئۇسۇلى

Native ياكى Wasm-GC ئاستىدا release ئۆلچەم سىنىقىنى ئىجرا قىلىڭ:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

ئۆلچەم سىناق سىنارىيەسى ئارقىلىق ئىجرا قىلىپ، سېلىشتۇرۇش گرافىكى ياكى قىزىق نۇقتا تەھلىلى نەتىجىسىنى چىقىرىڭ:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## باھالاش تۈرلىرى

- `push_u32_le_4k` / `push_u64_le_4k`: كىچىك ئېندېكسلىق 32 بىت ۋە 64 بىت ئىشارەتسىز پۈتۈن سانلارنى توپ-توپ قىلىپ يېزىش
- `push_bytes_64k` / `push_utf8_4k`: چوڭ ھەجىملىك بايت كەسكىنىنى قوشۇش ۋە ASCII/UTF-8 سىمۋوللار تىزىقىنى كودلاپ يېزىش
- `frame_mux_4k`: ئۇزۇنلۇقنى كېيىن تولدۇرۇش（`patch_uint32_le`）ئىقتىدارى بار كۆپ رامكىلىق ئىككىلىك باغلامانى قوشۇپ يېزىش
- `find_byte_4k` / `find_crlf_4k`: `ReadBuf` ئارقىلىق بىر بايت（`\n`）ۋە سەپ ئالماشتۇرۇش بەلگىسىنى（`\r\n`）يۇقىرى سۈرئەتتە سىكاننىرلاش
- `parse_i64_64x18`: `ReadBuf::parse_ascii_int64` ئارقىلىق ASCII ئونلۇق پۈتۈن سانلارنى توپ-توپ قىلىپ تەھلىل قىلىش
