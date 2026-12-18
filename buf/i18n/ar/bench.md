بناءً على Apple M2 Max (ARM64 / macOS) وAMD Ryzen AI Max+ 395 (x86_64 / Linux)، مقارنة إنتاجية القراءة والكتابة والتغليف لكلٍّ من `@buf.ByteBuf` و`@buf.ReadBuf` والمكتبة القياسية الرسمية لـ MoonBit `@buffer.Buffer` (`moonbitlang/core/buffer`) تحت أهداف Native وWasm-GC release:

![مقارنة إنتاجية MoonBit buf مع مكتبة buffer القياسية](https://x-0.kdns.fr/tn2p0Ne2moRR-vk992AdJAIZx3fncxyhVI8Qd8h1qGM)

- `push_u32_le_4k` و`push_u64_le_4k`: كتابة متتالية لأعداد صحيحة بنظام little-endian، لاختبار استراتيجية توسيع المصفوفة الواحدة وتكاليف الكتابة الناتجة عن تجميع البايتات مضمَّنًا
- `push_bytes_64k` و`frame_mux_4k`: تغطية إضافة شرائح كبيرة، ومسار إعادة استخدام دمج الرؤوس وعناصر نائبة وإعادة الكتابة في الموقع عبر `patch_uint32_le`
- `push_utf8_4k`: استخدام مسار سريع لـ ASCII لنسخ بايتات الترميز دفعةً واحدة مباشرةً، لتجنُّب فحص كل حرف على حدة والتوسعات المتكررة
- `find_byte_4k` و`find_crlf_4k`: يتبنى `ReadBuf` تقنية SWAR للكشف المتوازي عن الفواصل باستخدام أقنعة بايتات داخل الكلمة، مما يقلل فروع التحقق لكل بايت على حدة
