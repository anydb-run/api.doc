# anydb/icode

Βιβλιοθήκη MoonBit για columnar binary σειριοποίηση και αποσειριοποίηση, με διπλό στόχο Native (LLVM) και Wasm-GC, με byte-προς-byte συμβατό little-endian wire protocol σε σχέση με την εκδοχή Rust `icode` και την εκδοχή JS `@i18n.site/icode`.

Τα πεδία ίδιου τύπου αναδιατάσσονται σε στήλες, σε συνδυασμό με bit-level compression, PFOR outlier patching, segmentized string dictionaries και v128 SIMD / scalar channels, ισορροπώντας υψηλό throughput με ελάχιστο encoded size.

## Εγκατάσταση και διαμόρφωση

Προσθέστε την εξάρτηση runtime στο project και εγκαταστήστε το CLI tool code generation:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Στον κατάλογο πακέτων που απαιτείται κωδικοποίηση και αποκωδικοποίηση, διαμορφώστε το `moon.pkg` (χρησιμοποιώντας τον χώρο ονομάτων ιδιοτήτων εξωτερικών εργαλείων του MoonBit `#icode.*`, μηδενικές προειδοποιήσεις μεταγλωττιστή, δεν απαιτείται απενεργοποίηση καμίας ειδοποίησης):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## Γρήγορο ξεκίνημα

Επισημάνετε τη δομή ή την απαρίθμηση με `#icode._` (ή επισημάνετε ξεχωριστά τα `#icode.encode` / `#icode.decode`):

```moonbit
#icode._
pub enum Kind {
  Sensor
  Gateway
}

#icode._
pub struct Metric {
  id : UInt
  kind : Kind
  label : String
  value : Float
}
```

Τρέξτε το `icode-gen` για γεννήσιμο `*.icode.mbt` encoding/decoding code στον ίδιο κατάλοπο (CI check mode χρησιμοποιεί `icode-gen --check`):

```bash
icode-gen
icode-gen --check
```

Άμεση σειριοποίηση ή αποσειριοποίηση σε business code:

```moonbit
// Άμεση κωδικοποίηση και αποκωδικοποίηση
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// Επαναχρησιμοποίηση output buffer για μείωση memory allocation
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Προσαρμοσμένο ανώτατο όριο decoding (αποφυγή κακόβουλων malformed inputs)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## Δομή modules

- `anydb/icode/lib`: Κεντρική columnar binary runtime (`Encode`, `Decode`, `Out`, `IcodeError`, SIMD και scalar compression decoders)
- `anydb/icode/ast`: Βιβλιοθήκη ανάλυσης σύνταξης και δημιουργίας κώδικα `#icode.*` βασισμένη στο `moonbitlang/parser`
- `anydb/icode/icode-gen`: Ανεξάρτητο executable tool code generation `icode-gen`, σαρώνει source code και παράγει `*.icode.mbt`

## Benchmarking

Με βάση τέσσερις benchmark sets `log`, `mesh`, `minecraft_savedata`, `mk48`, σύγκριση επίσημου `moonbitlang/protobuf` και `@json` σε Native (Apple M2 Max) και Wasm-GC (moonrun release):

- Σε σύγκριση με το `moonbitlang/protobuf`: γεωμετρικός μέσος όρος αύξησης απόδοσης σειριοποίησης σε δύο στόχους 16,5x (Native 31,0x, Wasm-GC 8,8x), αύξηση αποσειριοποίησης 10,8x (Native 8,9x, Wasm-GC 13,0x), μείωση αρχικού μεγέθους 57,5%
- Σε σύγκριση με το `core/json`: γεωμετρικός μέσος όρος αύξησης απόδοσης σειριοποίησης σε δύο στόχους 23,6x (Native 33,1x, Wasm-GC 16,8x), αύξηση αποσειριοποίησης 28,8x (Native 26,7x, Wasm-GC 31,1x), μείωση αρχικού μεγέθους 87,6%

![Σύγκριση απόδοσης σειριοποίησης και αποσειριοποίησης MoonBit (Native και Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Σύγκριση encoded size MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
