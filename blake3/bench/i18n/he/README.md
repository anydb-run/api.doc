# blake3/bench

מערכת בדיקות ביצועים להאש קריפטוגרפי BLAKE3 ולמיזוג עץ תת-מקוטעים, המודדת יבולת בין-פלטפורמית ומשווה אותה עם `blake3` ו-`b3_tree` הרשמיים ב-Rust.

הספרייה המרכזית נמצאת ב-[blake3](https://github.com/anydb-run/api/tree/main/blake3), וכלי הבדיקה הכלליים נמצאים ב-[bench](https://github.com/anydb-run/api/tree/main/bench).

## אופן ההפעלה

הפעלת בדיקות הביצועים במצב release תחת Native או Wasm-GC (הפלט כולל מדדים ב-JSON):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

הפעלת קבוצת הבקרה ב-Rust והבדיקה המקיפה בין-פלטפורמית ב-MoonBit:

```bash
bun ./blake3/bench/script/run.js
```

תצוגה מקדימה מקומית או יצירת תרשימי SVG להשוואה, וכן הפעלת דגימת נקודות חמות וניתוח WAT:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## פריטי הבדיקה

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: יבולת חישוב בודד של `@blake3.hash` בהיקפי קלט שונים
- `hash_blocks_4m`: הזמן הנדרש ל-`@blake3.hash_blocks` להפיק את כל האשים של התת-בלוקים בעומס גדול
- `merge_root`: הזמן הנדרש ל-`@blake3.merge_root` לבצע מיזוג עץ Merkle על מערך סיכומי תת-בלוקים
