# icode/bench

ערכת בדיקות בסיס לסריאליזציה ב-MoonBit, המשווה ביצועים וגודל של `icode`, `moonbitlang/protobuf` וספריית היסוד `@json` באותם סטי נתונים.

## סטי נתונים לבדיקה

- `log`: 10,000 רישומי גישה מבניים
- `mesh`: רשת 25,000 קודקודי משולש תלת־ממדי
- `minecraft_savedata`: 500 קבצי שמירה של שחקנים עם מקמתי תת־רמות עמוקות
- `mk48`: 1,000 פריימים של עדכון אובייקטים ושינוי טופוגרפיה בזמן אמת

## הרצת בדיקות

הרצת בדיקות בסיס בגרסת release תחת Native ו־Wasm-GC:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

הרצת כל בדיקות האימות המעגלי (round-trip) של קידוד ופיענוח ובדיקות עשן `@bench`:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## ניתוח ביצועים ויצירת גרפים

איסוף דגימות נקודות חום מ־Time Profiler ל־Native (macOS `xctrace`):

```bash
moon run --release --target native --profile icode/bench
```

ייצוא קוד אמצעי טקסטואלי (WAT) של Wasm-GC לניתוח חיבוי (inlining) ובדיקות גבולות:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

תצוגה מקדימה מקומית או העלאת גרפי SVG להשוואה בין שלוש הספריות ועידון מסמך הערכת הביצועים:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
