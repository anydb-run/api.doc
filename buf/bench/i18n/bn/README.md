# buf/bench

উচ্চ-কার্যক্ষমতাসম্পন্ন বাইট বাফার ও জিরো-কপি স্ক্যানিং বেঞ্চমার্ক সুট, এতে [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` ও `ReadBuf`)-কে স্ট্যান্ডার্ড লাইব্রেরির `@buffer.Buffer`, `BytesView` এবং স্কেলার পার্সিং বাস্তবায়নের সঙ্গে তুলনা করা হয়েছে।

## চালানোর পদ্ধতি

Native বা Wasm-GC-এর অধীনে release বেঞ্চমার্ক চালান:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

বেঞ্চমার্ক স্ক্রিপ্টের মাধ্যমে চালিয়ে তুলনামূলক চার্ট বা হটস্পট প্রোফাইল আউটপুট করুন:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## মূল্যায়নের বিষয়সমূহ

- `push_u32_le_4k` / `push_u64_le_4k`: লিটল-এন্ডিয়ান ক্রমের 32-বিট ও 64-বিট অনসাইনড পূর্ণসংখ্যা ব্যাচে লেখা
- `push_bytes_64k` / `push_utf8_4k`: বৃহৎ বাইট স্লাইস সংযোজন এবং ASCII/UTF-8 স্ট্রিং এনকোড করে লেখা
- `frame_mux_4k`: দৈর্ঘ্য পুনর্ভর্তিসহ (`patch_uint32_le`) একাধিক ফ্রেমের বাইনারি প্যাকেট মাল্টিপ্লেক্স করে লেখা
- `find_byte_4k` / `find_crlf_4k`: `ReadBuf`-এ একক বাইট (`\n`) এবং লাইনব্রেক (`\r\n`) দ্রুত স্ক্যান করা
- `parse_i64_64x18`: `ReadBuf::parse_ascii_int64` দিয়ে ASCII দশমিক পূর্ণসংখ্যা ব্যাচে পার্স করা
