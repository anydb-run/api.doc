# blake3

کتابخانهٔ هش رمزنگاری BLAKE3 و اعتبارسنجی درختچه‌های مرکلِ بلوکی، با رابط و رفتار سازگار با مشخصات [b3_tree](https://github.com/u220/b3_tree) در Rust.

از هش‌سازی یک‌باره، خلاصهٔ افزایشیِ جریان‌ای، خروجیِ گسترش‌پذیر با طول دلخواهِ XOF، تأیید پیامِ کلیددار، اشتقاق کلیدِ مبتنی بر زمینه، فراخوانِ پس‌زمینهٔ هر زیرهشِ بلوکی و ادغامِ جریان‌ای بلوک‌ها (`Merger`) پشتیبانی می‌کند؛ در هدف Native، افزونه‌های C را با بهره‌گیری از ARMv8 NEON و x86_64 AVX-512F+BW / AVX2 در زمان اجرا توزیع می‌کند؛ در هدف Wasm، فشرده‌سازی موازی SIMD128 را فعال می‌کند؛ و در اهداف Wasm-GC و JS، پیاده‌سازیِ ثبت‌کننده‌ایِ اسکالرِ بدون تخصیص اجرا می‌شود.

## مثال استفاده

در `moon.pkg` وارد کنید:

```moonbit
import {
  "anydb/api/blake3",
}
```

محاسبهٔ خلاصهٔ استاندارد، هشِ کلیددار و ادغامِ افزایشیِ مبتنی بر بلوک:

```moonbit
// هش یک‌باره استاندارد و هش برش
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// تأیید با کلید و استخراج کلید مبتنی بر زمینه
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// خروجیِ زیرهشِ هر بلوک را یک‌باره تولید کنید؛ برای ادامهٔ انتقال از نقطهٔ وقفه و اعتبارسنجیِ بلوکی
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// زیرهشِ یک بلوک داده‌ای را در محلِ offset به‌صورت مستقل محاسبه کنید، سپس با ادغامِ مرتب، هشِ ریشه را بازسازی کنید
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

هش‌سازیِ افزایشیِ جریان‌ای، فراخوانِ پس‌زمینهٔ زیرهشِ هر بلوک و ادغامِ جریان‌ایِ ریشه:

```moonbit
// نوشتن جریان‌ای استاندارد و خروجی قابل‌توسعه (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// به‌صورت جریان‌ای بنویسید و در مرزِ بلوک‌ها فراخوانِ زیرهش را فعال کنید
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// با استفاده از ادغام‌گرِ جریان‌ای، زیرهش‌ها را به‌ترتیب وارد کنید تا هشِ ریشه بازسازی شود
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## توضیحات رابط

### حالت‌های خلاصه پایه و کلید

- `empty_hash()`: خلاصهٔ استاندارد BLAKE3 را برای ورودیِ خالی برمی‌گرداند
- `hash(data)`: خلاصهٔ استانداردِ `BytesView` را محاسبه می‌کند
- `hash_xof(data, out_len)`: هش خروجی قابل‌توسعه با طول بایتی مشخص تولید می‌کند
- `keyed_hash(key, data)`: با استفاده از کلید، BLAKE3-MAC را محاسبه می‌کند
- `derive_key(context, key_material)`: کلیدی را بر پایهٔ رشتهٔ زمینهٔ تفکیک‌شده از نظر دامنه مشتق می‌کند
- `hash_uint64_block(m0, ..., m15, block_len)`: فشرده‌سازیِ بدون تخصیصِ یک بلوکِ بارگذاری‌شده در ثبت‌کنندهٔ پیام را انجام می‌دهد و 64 بیتِ اولِ اعداد صحیحِ ترتیبِ little-endian را برمی‌گرداند

### درختچه‌های بلوکی و ادغامِ موازی

- `hash_with(data, on_block, block_size?)`: با اندازهٔ بلوکِ توانِ 2، هر بلوک را پیمایش کرده و `(offset, block_len, sub_hash)` را خروجی می‌دهد و هشِ ریشه را برمی‌گرداند
- `hash_blocks(data, block_size?)`: تاپلِ `(root_hash, block_hashes)` را برمی‌گرداند
- `part_hash(offset, is_only, data, block_size?)`: زیرهشِ یک بلوکِ داده‌ایِ هم‌تراز با `offset` را به‌صورت مستقل محاسبه می‌کند (اگر طولِ کل داده‌ها از اندازهٔ یک بلوک بیشتر نباشد، `is_only = true` تنظیم کنید)
- `merge_root(hashes)`: زیرهش‌های بلوکیِ مرتب را یک‌باره ادغام کرده و خلاصهٔ ریشه را بازسازی می‌کند
- `Merger`: `Merger()`، `push(sub_hash)`، `finalize()`، `reset()`، `count()`، `is_empty()`؛ برای ادغامِ افزایشیِ جریان‌ایِ زیرهش‌ها

### محاسبه افزایشی جریان‌ای و ثابت‌ها

- `Hasher(block_size?)`، `Hasher::keyed(key, block_size?)`، `Hasher::derive_key(context, block_size?)`، `Hasher::with_callback(on_block, block_size?)`: انواع هش‌سازهای جریان‌ای را ایجاد می‌کنند
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: دادهٔ `BytesView` را به‌صورت افزایشی الحاق می‌کنند، خلاصه را استخراج می‌کنند یا وضعیت را بازنشانی می‌کنند
- `OUT_LEN`، `KEY_LEN`، `CHUNK_LEN`، `MIN_SIZE`: ثابت‌های طولِ استاندارد
- `Blake3Error`: `InvalidBlockSize`، `InvalidOffset`، `InvalidLength`؛ دارای متد `message()`

## ارزیابی عملکرد

${ ./bench.md }

کد منبعِ ارزیابی و اسکریپت‌های رسم‌نمایی را در [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench) ببینید.
