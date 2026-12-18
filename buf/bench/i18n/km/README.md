# buf/bench

ឈុតតេស្តប្រៀបធៀបប្រសិទ្ធភាពខ្ពស់សម្រាប់ប៊ូហ្វើរប៊ីត និងការស្កេនគ្មានការចម្លងទិន្នន័យ ដោយប្រៀបធៀប [buf](https://github.com/anydb-run/api/tree/main/buf)（`ByteBuf` ជាមួយ `ReadBuf`）ជាមួយសៀវភៅស្តង់ដារ `@buffer.Buffer`, `BytesView` និងការអនុវត្តការវិភាគតម្លៃស្កាលែរ។

## របៀបដំណើរការ

ដំណើរការតេស្តប្រៀបធៀបកម្រិត release ក្រោម Native ឬ Wasm-GC៖

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

ដំណើរការតាមរយៈស្គ្រីបតេស្តប្រៀបធៀប ហើយបង្ហាញតារាងប្រៀបធៀប ឬវិភាគចំណុចកកស្ទះ៖

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## ប្រធានបទវាយតម្លៃ

- `push_u32_le_4k` / `push_u64_le_4k`៖ ការសរសេរជាសំណុំនៃចំនួនគត់គ្មានសញ្ញា 32 ប៊ីត និង 64 ប៊ីត តាមលំដាប់ little-endian
- `push_bytes_64k` / `push_utf8_4k`៖ ការបន្ថែមស្លាយប៊ីត់ទំហំធំ និងការសរសេរខ្សែអក្សរ ASCII/UTF-8 ដែលបានកូដ
- `frame_mux_4k`៖ ការសរសេរជាសំណុំនៃផាត់ប៊ីនេរីច្រើនស៊ុម ដោយមានការបំពេញតម្លៃប្រវែងវិញ（`patch_uint32_le`）
- `find_byte_4k` / `find_crlf_4k`៖ ការស្កេនល្បឿនលឿនដោយ `ReadBuf` សម្រាប់ប៊ីត់តែមួយ（`\n`）និងសញ្ញាបញ្ចូលបន្ទាត់（`\r\n`）
- `parse_i64_64x18`៖ ការវិភាគជាសំណុំនៃចំនួនគត់ទសភាគ ASCII ដោយ `ReadBuf::parse_ascii_int64`
