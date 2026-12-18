# buf/bench

উচ্চ-কাৰ্যক্ষম বাইট বাফাৰ আৰু জীৰো-কপি স্কেনিং বেঞ্চমাৰ্ক সুট, যি [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` আৰু `ReadBuf`) ক মানক লাইব্ৰেৰীৰ `@buffer.Buffer`, `BytesView` আৰু স্কেলাৰ পাৰ্সিং কাৰ্যন্তৰণসমূহৰ সৈতে তুলনা কৰে।

## চলোৱাৰ পদ্ধতি

Native বা Wasm-GC ত release বেঞ্চমাৰ্ক চলাওক:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

বেঞ্চমাৰ্ক স্ক্ৰিপ্টৰে চলাই তুলনামূলক চাৰ্ট বা হটছ্পট প্ৰফাইল আউটপুট কৰাওক:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## পৰীক্ষাৰ বিষয়সমূহ

- `push_u32_le_4k` / `push_u64_le_4k`: লিটল-এণ্ডিয়ান ক্ৰমত 32-বিট আৰু 64-বিট অনচিহ্নিত পূৰ্ণসংখ্যাৰ গোটালী লেখা
- `push_bytes_64k` / `push_utf8_4k`: ডাঙৰ বাইট স্লাইচ সংযোজন আৰু ASCII/UTF-8 ষ্ট্ৰিং এনকোডিং লেখা
- `frame_mux_4k`: দৈৰ্ঘ্য পূৰণ (`patch_uint32_le`) সহ বহু-ফ্ৰেম বাইনাৰী পেকেট মাল্টিপ্লেক্স লেখা
- `find_byte_4k` / `find_crlf_4k`: `ReadBuf` ৰ একক বাইট (`\n`) আৰু নিউলাইন চৰ্চ (`\r\n`) দ্ৰুত স্কেন
- `parse_i64_64x18`: `ReadBuf::parse_ascii_int64` ৰে ASCII দশমিক পূৰ্ণসংখ্যা গোটালী পাৰ্সিং
