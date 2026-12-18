# ihash/bench

مجموعهٔ معیارهای هش‌گذاری سریع غیررمزنگاری و تولید جریان کلید؛ مقایسهٔ میزان پردازش [ihash](https://github.com/anydb-run/api/tree/main/ihash) با `Hasher` کتابخانهٔ استاندارد MoonBit و پیاده‌سازی مرجع Rust.

## نحوهٔ اجرا

اجرای معیارهای release در محیط Native یا Wasm-GC:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

اجرای گروه کنترل Rust و ارزیابی جامع چندهدفهٔ MoonBit:

```bash
bun ./ihash/bench/script/run.js
```

پیش‌نمایش یا تولید نمودارهای مقایسه‌ای SVG و اجرای تحلیل عملکرد:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## موارد ارزیابی

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: مقایسهٔ میزان پردازش خلاصهٔ `@ihash.hash64` و `Hasher` کتابخانهٔ استاندارد در طول‌های مختلف بایتی ورودی
- `stream_1m`: میزان پردازش تولید پیوستهٔ 1 MiB جریان کلید شبه‌تصادفی توسط `@ihash.Stream::fill`
