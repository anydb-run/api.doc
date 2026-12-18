בהתבסס על ארבע קבוצות הנתונים של [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata`, `mk48`), בסביבות Native (Apple M2 Max) ו-Wasm-GC (moonrun release), השוואת `icode` מול `moonbitlang/protobuf` הרשמי ו-`@json` מהספרייה הסטנדרטית:

- בהשוואה ל-`moonbitlang/protobuf`: הממוצע הגאומטרי של קצב ההסדרה לשני היעדים עלה פי 16.5, קצב ההסדרה ההפוכה עלה פי 10.8, הגודל המקורי צמצם ב-57.5%
- בהשוואה ל-`core/json`: הממוצע הגאומטרי של קצב ההסדרה לשני היעדים עלה פי 23.6, קצב ההסדרה ההפוכה עלה פי 28.8, הגודל המקורי צמצם ב-87.6%

![השוואת קצב ההסדרה והסדרה ההפוכה ב-MoonBit (Native ו-Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![השוואת גודל קידוד ב-MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- הממוצע הגאומטרי של עליית קצב בהשוואה ל-`moonbitlang/protobuf`: הסדרה פי 31.0, הסדרה ההפוכה פי 8.9
- הממוצע הגאומטרי של עליית קצב בהשוואה ל-`core/json`: הסדרה פי 33.1, הסדרה ההפוכה פי 26.7

- `log` (10,000 רשומות יומן מובנות): קצב ההסדרה `icode` 2.34k ops/s / `protobuf` 56.3 ops/s / `json` 106 ops/s; קצב ההסדרה ההפוכה `icode` 1.84k ops/s / `protobuf` 187 ops/s / `json` 81.9 ops/s
- `mesh` (25,000 משולשים תלת-ממדיים): קצב ההסדרה `icode` 749 ops/s / `protobuf` 38.8 ops/s / `json` 17.4 ops/s; קצב ההסדרה ההפוכה `icode` 823 ops/s / `protobuf` 80.1 ops/s / `json` 20.0 ops/s
- `minecraft_savedata` (500 תיקי שחקן משובצים): קצב ההסדרה `icode` 2.96k ops/s / `protobuf` 64.8 ops/s / `json` 97.2 ops/s; קצב ההסדרה ההפוכה `icode` 1.95k ops/s / `protobuf` 189 ops/s / `json` 79.5 ops/s
- `mk48` (1,000 עדכוני ישויות): קצב ההסדרה `icode` 657 ops/s / `protobuf` 26.2 ops/s / `json` 15.8 ops/s; קצב ההסדרה ההפוכה `icode` 311 ops/s / `protobuf` 51.7 ops/s / `json` 13.9 ops/s

### Wasm-GC (moonrun · release)

- הממוצע הגאומטרי של עליית קצב בהשוואה ל-`moonbitlang/protobuf`: הסדרה פי 8.8, הסדרה ההפוכה פי 13.0
- הממוצע הגאומטרי של עליית קצב בהשוואה ל-`core/json`: הסדרה פי 16.8, הסדרה ההפוכה פי 31.1

- `log` (10,000 רשומות יומן מובנות): קצב ההסדרה `icode` 673 ops/s / `protobuf` 63.9 ops/s / `json` 80.5 ops/s; קצב ההסדרה ההפוכה `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64.5 ops/s
- `mesh` (25,000 משולשים תלת-ממדיים): קצב ההסדרה `icode` 346 ops/s / `protobuf` 54.3 ops/s / `json` 11.9 ops/s; קצב ההסדרה ההפוכה `icode` 551 ops/s / `protobuf` 39.9 ops/s / `json` 12.0 ops/s
- `minecraft_savedata` (500 תיקי שחקן משובצים): קצב ההסדרה `icode` 900 ops/s / `protobuf` 81.2 ops/s / `json` 81.0 ops/s; קצב ההסדרה ההפוכה `icode` 2.00k ops/s / `protobuf` 101 ops/s / `json` 57.5 ops/s
- `mk48` (1,000 עדכוני ישויות): קצב ההסדרה `icode` 253 ops/s / `protobuf` 31.2 ops/s / `json` 8.7 ops/s; קצב ההסדרה ההפוכה `icode` 309 ops/s / `protobuf` 25.8 ops/s / `json` 7.9 ops/s

### גודל קידוד וסיכום דטרמיניסטי

- `log` (10,000 רשומות יומן מבני): `icode` 351.4 KiB (359805 B, fnv64 `4656c3b0436bcfb2`), `protobuf` 864.9 KiB (חסכון 59.4%), `json` 1.76 MiB (חסכון 80.5%)
- `mesh` (25,000 משולשים תלת-ממדיים): `icode` 1.00 MiB (1050106 B, fnv64 `cdc60e698f493558`), `protobuf` 1.67 MiB (חסכון 40.0%), `json` 7.47 MiB (חסכון 86.6%)
- `minecraft_savedata` (500 תיקי שחקן משובצים): `icode` 168.1 KiB (172086 B, fnv64 `ccb4ad8c8fd59e6a`), `protobuf` 599.2 KiB (חסכון של 72.0%), `json` 1.64 MiB (חסכון של 90.0%)
- `mk48` (1,000 עדכוני ישויות): `icode` 856.1 KiB (876601 B, fnv64 `379d8bf345a2631c`), `protobuf` 1.75 MiB (חסכון של 52.2%), `json` 9.21 MiB (חסכון של 90.9%)
