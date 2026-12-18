בהשוואה בין Apple M2 Max (ARM64 / macOS) ל-AMD Ryzen AI Max+ 395 (x86_64 / Linux), תחת יעדי Native ו-Wasm-GC release, נבחנים יבול הקריאה והכתיבה והעטיפה של `@buf.ByteBuf`, `@buf.ReadBuf` ושל הספרייה הסטנדרטית הרשמית של MoonBit, `@buffer.Buffer` (`moonbitlang/core/buffer`):

![השוואת יבול בין buf של MoonBit לבין buffer מהספרייה הסטנדרטית](https://x-0.kdns.fr/tn2p0Ne2moRR-vk992AdJAIZx3fncxyhVI8Qd8h1qGM)

- `push_u32_le_4k` ו-`push_u64_le_4k`: כתיבה רציפה של מספרים שלמים בפורמט little-endian, לבדיקת אסטרטגיית הרחבת המערך הבודד ועלויות הכתיבה הנובעות מאריזת בתים מקוונת
- `push_bytes_64k` ו-`frame_mux_4k`: כסימת הוספת נתחים גדולים, לצד איחוי ראשים, מקומות עתודה ומסלול מימוש חוזר של `patch_uint32_le` למילוי במקום
- `push_utf8_4k`: מסלול מהיר ל-ASCII מעתיק בתים מקודדים בגושיות ישירות, תוך הימנעות מסריקה תו־בא־תו ומהרחבות חוזרות
- `find_byte_4k` ו-`find_crlf_4k`: `ReadBuf` משתמש במסכות בתים בתוך מילה באמצעות SWAR לזיהוי מפרידים במקביל, ובכך מפחית בדיקות ענף בת־בא־בת
