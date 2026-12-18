# blake3/bench

مجموعهٔ محک‌های عملکرد برای هش رمزنگاری BLAKE3 و ادغام درخت‌های فرعی قطعه‌بندی‌شده، که توان عملیاتی را در اهداف مختلف اندازه‌گیری می‌کند و با `blake3` رسمی Rust و `b3_tree` ارزیابی و مقایسه می‌کند.

کتابخانهٔ اصلی در [blake3](https://github.com/anydb-run/api/tree/main/blake3) قرار دارد و ابزارهای عمومی محک‌زنی را می‌توانید در [bench](https://github.com/anydb-run/api/tree/main/bench) بیابید.

## نحوهٔ اجرا

اجرای محک‌های release در Native یا Wasm-GC (با خروجی شاخص‌های JSON):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

اجرای گروه مرجع Rust و ارزیابی جامع MoonBit در اهداف مختلف:

```bash
bun ./blake3/bench/script/run.js
```

پیش‌نمایش محلی یا تولید نمودارهای SVG مقایسه‌ای، و نیز اجرای نمونه‌برداری از نقاط داغ و تحلیل WAT:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## موارد ارزیابی

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: توان عملیاتی خلاصه‌سازی یک‌بارهٔ `@blake3.hash` برای اندازه‌های مختلف ورودی
- `hash_blocks_4m`: زمان لازم برای تولید هش همهٔ زیربلوک‌ها توسط `@blake3.hash_blocks` روی بار دادهٔ بزرگ
- `merge_root`: زمان لازم برای ادغام درخت Merkle آرایه‌ای از خلاصه‌های زیربلوک توسط `@blake3.merge_root`
