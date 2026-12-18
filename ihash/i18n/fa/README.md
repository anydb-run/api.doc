# ihash

کتابخانهٔ سریع هش، XOF و جریان کلید با قابلیت seek، مبتنی بر تابع چرخهٔ AES و چینش درختی چندلایهٔ SIMD؛ رفتار آن با پروتکل [ihash](https://github.com/u220/ihash) در Rust هم‌راستا است و خروجی بیتی تمام اهدافِ بک‌اند یکسان است.

اهداف Native از ARMv8 Crypto AES و x86_64 AVX-512 VAES / AES-NI بهره می‌برند (توزیع در زمان اجرا، با بازگشت به حالت اسکالار برای سازگاری با پردازنده‌های فاقد دستورهای سخت‌افزاری)؛ اهداف Wasm از SIMD128 VPERM AES استفاده می‌کنند و اهداف Wasm-GC و JS از T-Table AES بدون تخصیص هیپ اجرا می‌شوند. این کتابخانه خلاصه‌های چندعرضی، هش افزایشی با `Hasher` و خوانندهٔ جریان کلید `Stream` را فراهم می‌کند که از `seek` / `fork` پشتیبانی می‌کند.

## نمونه استفاده

در `moon.pkg` وارد کنید:

```moonbit
import {
  "anydb/api/ihash",
}
```

محاسبهٔ خلاصه‌هایی با عرض‌های مختلف، نوشتن افزایشی و تولید جریان کلید قطعی:

```moonbit
// محاسبهٔ یک‌بارهٔ خلاصه‌های 64 بیتی و 256 بیتی
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// نوشتن افزایشی و جریان‌دار انواع مقادیر اسکالار و برش‌های بایتی
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// ایجاد جریان کلیدی با قابلیت دسترسی تصادفی (seek) و شاخه‌بندی (fork)
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## توضیحات رابط

### محاسبهٔ خلاصه

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: یک `BytesView` بدون کپی دریافت می‌کنند و در صورت تمایل `seed` را مشخص می‌کنند تا خلاصه‌هایی با عرض‌های مختلف و ترتیب little-endian محاسبه شود.
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: رابط‌های خلاصهٔ بدون کپی مخصوص `FixedArray[Byte]`

### نوشتن افزایشی و جریان کلید

- `Hasher`: `Hasher(seed?)`، `reset()`، `write_byte`، `write_uint16`، `write_uint32`، `write_uint64`، `write_uint128`، `update(view)`، `finalize`، `finalize_uint128`
- `Stream`: `Stream(data, seed?)`، `from_root(root)`، `root()`، `position()`، `seek(pos)`، `fork(label)`، `fill(dst, offset?, length?)`، `fill_uint64(dst, offset?, length?)`، `xor_in_place(buf, offset?, length?)`، `next_uint64()`

## ارزیابی عملکرد

${ ./bench.md }

کد منبع ارزیابی و اسکریپت رسم نمودارها را در [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench) ببینید.
