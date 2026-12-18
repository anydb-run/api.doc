Με βάση τέσσερις συλλογές δεδομένων από το [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata`, `mk48`), σε Native (Apple M2 Max) και Wasm-GC (moonrun release), συγκρίνεται το `icode` με το επίσημο `moonbitlang/protobuf` και την βιβλιοθήκη προτύπου `@json`:

- Σε σύγκριση με το `moonbitlang/protobuf`: γεωμετρική μέση απόδοση διπλής στόχευσης, σειριοποίηση ×16,5, αποσειριοποίηση ×10,8, αρχικός όγκος −57,5%
- Σε σύγκριση με το `core/json`: γεωμετρική μέση απόδοση διπλής στόχευσης, σειριοποίηση ×23,6, αποσειριοποίηση ×28,8, αρχικός όγκος −87,6%

![Σύγκριση απόδοσης σειριοποίησης και αποσειριοποίησης του MoonBit (Native και Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Σύγκριση όγκου κωδικοποίησης MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- Σε σύγκριση με το `moonbitlang/protobuf` γεωμετρική μέση απόδοση, σειριοποίηση ×31,0, αποσειριοποίηση ×8,9
- Σε σύγκριση με το `core/json` γεωμετρική μέση απόδοση, σειριοποίηση ×33,1, αποσειριοποίηση ×26,7

- `log` (10.000 δομημένες καταγραφές): απόδοση σειριοποίησης `icode` 2,34k ops/s / `protobuf` 56,3 ops/s / `json` 106 ops/s; απόδοση αποσειριοποίησης `icode` 1,84k ops/s / `protobuf` 187 ops/s / `json` 81,9 ops/s
- `mesh` (25.000 τρισδιάστατα τρίγωνα): απόδοση σειριοποίησης `icode` 749 ops/s / `protobuf` 38,8 ops/s / `json` 17,4 ops/s; απόδοση αποσειριοποίησης `icode` 823 ops/s / `protobuf` 80,1 ops/s / `json` 20,0 ops/s
- `minecraft_savedata` (500 ενσωματωμένα αρχεία παικτών): απόδοση σειριοποίησης `icode` 2,96k ops/s / `protobuf` 64,8 ops/s / `json` 97,2 ops/s; απόδοση αποσειριοποίησης `icode` 1,95k ops/s / `protobuf` 189 ops/s / `json` 79,5 ops/s
- `mk48` (1.000 ενημερώσεις οντοτήτων): απόδοση σειριοποίησης `icode` 657 ops/s / `protobuf` 26,2 ops/s / `json` 15,8 ops/s; απόδοση αποσειριοποίησης `icode` 311 ops/s / `protobuf` 51,7 ops/s / `json` 13,9 ops/s

### Wasm-GC (moonrun · release)

- Σε σύγκριση με το `moonbitlang/protobuf` γεωμετρική μέση απόδοση, σειριοποίηση ×8,8, αποσειριοποίηση ×13,0
- Σε σύγκριση με το `core/json` γεωμετρική μέση απόδοση, σειριοποίηση ×16,8, αποσειριοποίηση ×31,1

- `log` (10.000 δομημένες καταγραφές): απόδοση σειριοποίησης `icode` 673 ops/s / `protobuf` 63,9 ops/s / `json` 80,5 ops/s; απόδοση αποσειριοποίησης `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64,5 ops/s
- `mesh` (25.000 τρισδιάστατα τρίγωνα): απόδοση σειριοποίησης `icode` 346 ops/s / `protobuf` 54,3 ops/s / `json` 11,9 ops/s; απόδοση αποσειριοποίησης `icode` 551 ops/s / `protobuf` 39,9 ops/s / `json` 12,0 ops/s
- `minecraft_savedata` (500 ενσωματωμένα αρχεία παικτών): απόδοση σειριοποίησης `icode` 900 ops/s / `protobuf` 81,2 ops/s / `json` 81,0 ops/s; απόδοση αποσειριοποίησης `icode` 2,00k ops/s / `protobuf` 101 ops/s / `json` 57,5 ops/s
- `mk48` (1.000 ενημερώσεις οντοτήτων): απόδοση σειριοποίησης `icode` 253 ops/s / `protobuf` 31,2 ops/s / `json` 8,7 ops/s; απόδοση αποσειριοποίησης `icode` 309 ops/s / `protobuf` 25,8 ops/s / `json` 7,9 ops/s

### Όγκος κωδικοποίησης και ντετερμινιστικά συνοψίσματα

- `log` (10.000 δομημένες εγγραφές καταγραφής): `icode` 351,4 KiB (359805 B, fnv64 `4656c3b0436bcfb2`), `protobuf` 864,9 KiB (οικονομία 59,4%), `json` 1,76 MiB (οικονομία 80,5%)
- `mesh` (25.000 τρισδιάστατα τρίγωνα): `icode` 1,00 MiB (1050106 B, fnv64 `cdc60e698f493558`), `protobuf` 1,67 MiB (οικονομία 40,0%), `json` 7,47 MiB (οικονομία 86,6%)
- `minecraft_savedata` (500 νεστωμένα αρχεία παικτών): `icode` 168.1 KiB (172086 B, fnv64 `ccb4ad8c8fd59e6a`), `protobuf` 599.2 KiB (μείωση 72.0%), `json` 1.64 MiB (μείωση 90.0%)
- `mk48` (1 χιλ. ενημερώσεις οντοτήτων): `icode` 856.1 KiB (876601 B, fnv64 `379d8bf345a2631c`), `protobuf` 1.75 MiB (μείωση 52.2%), `json` 9.21 MiB (μείωση 90.9%)
