מבוסס על Apple M2 Max (ARM64) ו-AMD Ryzen AI Max+ 395 (x86_64), להשוואת יבול היצירה, ההדמיה והאימות של `@captcha` (C מקומי/SIMD ו-Wasm-GC) וכן של Rust [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify) בגודל קנבס ברירת המחדל:

![השוואת יבול של MoonBit captcha ו-Rust captcha_verify](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- בתהליך היצירה המלא נמדדים בנפרד זמני הדמיה של חלקיקים וזמני קידוד WebP דינמי; בצד ה-Native מופעל מערך מבנים לפאזות חלקיקים, ציור תאורת שמיים ב-NEON / AVX2 ועיור כתמי אור ללא ענפים
- הסקת קואורדינטות המטרה (`targets`) ואימות הלחיצה (`verify`) כרוכים רק בחישוב מצב של BLAKE3 ו-WyRand, ללא צורך בקידוד או בפענוח של בופר הפיקסלים
- Wasm-GC ו-Native מייצרים, תחת אותה תצורה, מלח וזרע, מיקומי פגיעה זהים לכל קואורדינטה
