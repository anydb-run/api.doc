בהתבסס על Apple M2 Max (ARM64 / ARMv8 Crypto) ו-AMD Ryzen AI Max+ 395 (x86_64 / AVX-512 VAES + AES-NI), השוואת יבול של `@ihash`, Rust [ihash](https://github.com/u220/ihash) ו-`@builtin.Hasher` מספריית התקן של MoonBit, בהודעות בגדלים שונים ובמילוי זרם מפת CTR:

![השוואת יבול של MoonBit ihash, Rust ihash וספריית התקן](https://x-0.kdns.fr/I4uIvO08D4440cXCjesy9TgTYmlk9KQHWB1oMiPtF6g)

- טווח הודעות קצרות (מ-`hash_16b` עד `hash_256b`): הדגשה של מדידת העלויות הקבועות של מוסכמות קריאה, הכנת מסגרת ערימה וקיפול AES במעגל יחיד
- טווח הודעות בינוניות-גדולות (מ-`hash_1k` עד `hash_1m`): יעדי Native מנצלים צינורות הוראות חומרה רב-ערוציים לקיפול מקבילי של בלוקי קלט, תוך העמסה מירבית על רוחב הפס לגישה לזיכרון ולפיענוח
- `stream_1m`: הערכת יבול הפלט של `Stream::fill` ליצירה בכמויות של זרם מפת AES-CTR באמצעות הוראות חומרה
- יעד Wasm-GC מריץ מימוש T-Table AES ללא הקצאת ערימה, תוך הבטחת תאימות ביטית למימושי הייחוס של Native ו-Rust
