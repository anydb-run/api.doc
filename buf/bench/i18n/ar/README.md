# buf/bench

مجموعة اختبارات معيارية عالية الأداء لمخازن البايت المؤقتة والمسح بدون نسخ، تقارن بين [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` و`ReadBuf`) والمكتبة القياسية `@buffer.Buffer` و`BytesView` وتطبيقات التحليل العددي.

## طريقة التشغيل

تشغيل الاختبارات المعيارية في وضع الإصدار (release) على بيئة Native أو Wasm-GC:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

التشغيل عبر سكربت الاختبارات المعيارية لإنتاج رسوم بيانية مقارنة أو تحليل نقاط الأداء الساخنة:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## بنود التقييم

- `push_u32_le_4k` / `push_u64_le_4k`: كتابة دفعات من الأعداد الصحيحة غير الموقعة بحجم 32 و64 بت بنظام الترتيب little-endian
- `push_bytes_64k` / `push_utf8_4k`: إلحاق شرائح بايت كبيرة وكتابة سلاسل نصية مشفرة بـ ASCII/UTF-8
- `frame_mux_4k`: كتابة حزم ثنائية متعددة الإطارات مع إعادة ملء حقل الطول (باستخدام `patch_uint32_le`)
- `find_byte_4k` / `find_crlf_4k`: مسح سريع باستخدام `ReadBuf` للعثور على بايت واحد (`\n`) أو رمز سطر جديد (`\r\n`)
- `parse_i64_64x18`: تحليل دفعات من الأعداد الصحيحة العشرية الممثلة بـ ASCII باستخدام `ReadBuf::parse_ascii_int64`
