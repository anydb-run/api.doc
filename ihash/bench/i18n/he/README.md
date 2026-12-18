# ihash/bench

ערכת בדיקת ביצועים לחשבוניות מהירות לא-קריפטוגרפיות ולגנרטת זרמי מפתחות, המשווה את יבולת העיבוד של [ihash](https://github.com/anydb-run/api/tree/main/ihash) מול `Hasher` מספריית התקן של MoonBit ומול יישום ההתייחסות של Rust.

## אופן ההפעלה

הפעלת בדיקת הביצועים במצב release תחת Native או Wasm-GC:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

הפעלת קבוצת השוואת Rust והבדיקה המקיפה של MoonBit בין יעדים שונים:

```bash
bun ./ihash/bench/script/run.js
```

תצוגה מקדימה או יצירת תרשימי SVG להשוואה, וכן הפעלת ניתוח ביצועים:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## פריטי הבדיקה

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: השוואת יבולת התקצירים של `@ihash.hash64` מול `Hasher` מספריית התקן עבור אורכי קלט שונים בבתים
- `stream_1m`: יבולת העיבוד של `@ihash.Stream::fill` בעת יצירה רציפה של זרם מפתחות מזויף בגודל 1 MiB
