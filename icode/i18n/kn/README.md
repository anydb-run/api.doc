# anydb/icode

Native (LLVM) ಮತ್ತು Wasm-GC ಎರಡೂ ಗುರಿಗಳಿಗೆ ಹೊಂದುವಂತೆ ವಿನ್ಯಾಸಗಿಸಿದ MoonBit ಕೋಲ್ಮ್ ಆಧಾರಿತ ಡೈನರಿ ಸೀರೀಲೈಸೇಶನ್ ಮತ್ತು ಡೀಸೀರೀಲೈಸೇಶನ್ ಲೈಬ್ರೇರಿ; Rust ಆವೃತ್ತಿಯ `icode` ಮತ್ತು JS ಆವೃತ್ತಿಯ `@i18n.site/icode` ಗೆ ಲೀಟಲ್-ಎಂಡಿಯನ್ ಲೈನ್ ಪ್ರೋಟೋಕಾಲ್‌ನಲ್ಲಿ ಬೈಟ್-ಬೈಟ್ ಸಂಪೂರ್ಣ ಸಹವ್ಯವಹಾರ ಸಾಮರ್ಥ್ಯವನ್ನು ನೀಡುತ್ತದೆ.

ಒಂದೇ ರೀತಿಯ ಕ್ಷೇತ್ರಗಳನ್ನು ಕೋಲ್ಮ್‌ಗಳಾಗಿ ಮರುರಚಿಸಿ, ಬಿಟ್ ಸಂಕೋಚನ, PFOR ಅಸಾಮಾನ್ಯತೆ ಪೂರಕೆ, ಸ್ಟ್ರಿಂಗ್ ಪಾರ್ಟೀಶನ್ಡ್ ಡಿಸ್ಫಿನಾರಿ ಮತ್ತು v128 SIMD / ಸ್ಕ್ಯಾಲಾರ್ ಚಾನೆಲ್‌ಗಳೊಂದಿಗೆ ಸೇರಿಸಿ, ಎತ್ತರದ ಥ್ರೂಪಟ್ ಮತ್ತು ಕಡಿಮೆ ಎನ್‌ಕೋಡಿಂಗ್ ಗಾತ್ರ ಎರಡನ್ನೂ ಪಡೆಯಲಾಗುತ್ತದೆ.

## ಸ್ಥಾಪನೆ ಮತ್ತು ಸೆಟಪ್

ಪ್ರಾಜೆಕ್ಟ್‌ನಲ್ಲಿ ರನ್‌ಟೈಮ್ ಅವಲಂಬನೆಗಳನ್ನು ಸೇರಿಸಿ ಮತ್ತು ಕೋಡ್ ಉತ್ಪಾದನೆ ಕಮಾಂಡ್-ಲೈನ್ ಟೂಲ್‌ನನ್ನು ಸ್ಥಾಪಿಸಿ:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

ಕೋಡ್ ಮತ್ತು ಡಿಕೋಡ್ ಮಾಡಬೇಕಿರುವ ಪ್ಯಾಕೇಜ್ ಡೈರೆಕ್ಟರಿಯಲ್ಲಿ `moon.pkg` ಅನ್ನು ಸೆಟ್ ಅಪ್ ಮಾಡಿ (MoonBit ಹೊರಗಿನ ಉಪಕರಣ ಗುಣಲಕ್ಷಣಗಳ ನೇಮ್‌ಸ್ಪೇಸ್ `#icode.*` ಅನ್ನು ಬಳಸಿ; ಕಂಪೈಲರ್‌ನಲ್ಲಿ ಶೂನ್ಯ ಎಚ್ಚರಿಕೆಗಳು, ಯಾವುದೇ ಎಚ್ಚರಿಕೆಗಳನ್ನು ಆಫ್ ಮಾಡಲು ಅಗತ್ಯವಿಲ್ಲ):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## ವೇಗದ ಆರಂಭ

ಸ್ಟ್ರಕ್ಚರ್ ಅಥವಾ ಎನ್ಯುಮ್‌ನ ಮೇಲೆ `#icode._` ಅನ್ನು ಅಂಕಿತವಿಡಿ (ಅಥವಾ ಪ್ರತ್ಯೇಕವಾಗಿ `#icode.encode` / `#icode.decode` ಅನ್ನು ಅಂಕಿತವಿಡಿ):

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

`icode-gen` ಅನ್ನು ಚಲಾಯಿಸಿ ಅದೇ ಡೈರೆಕ್ಟರಿಯಲ್ಲಿ `*.icode.mbt` ಎನ್‌ಕೋಡಿಂಗ್/ಡೀಕೋಡಿಂಗ್ ಕೋಡ್ ಉತ್ಪಾದಿಸಿ (CI ಪರಿಶೀಲನಾ ಮೋಡ್‌ಗೆ `icode-gen --check` ಬಳಸಿ):

```bash
icode-gen
icode-gen --check
```

ಬಿಜಿನೆಸ್ ಕೋಡ್‌ನಲ್ಲಿ ನೇರವಾಗಿ ಸೀರೀಲೈಸ್ ಅಥವಾ ಡೀಸೀರೀಲೈಸ್ ಮಾಡಿ:

```moonbit
// ನೇರ ಎನ್‌ಕೋಡಿಂಗ್ ಮತ್ತು ಡೀಕೋಡಿಂಗ್
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// ಔಟ್‌ಪುಟ್ ಬಫರ್‌ನ ಮರುಬಳಕೆ ಮೂಲಕ ಮೆಮೊರಿ ಆಲೋಕೇಶನ್ ಕಡಿಮೆ ಮಾಡಿ
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// ಕಸ್ಟಮ್ ಡೀಕೋಡ್ ಲೆಂಗ್ತ್ ಮಿತಿ (ದುರಾಸಫಾಳಿ ಮಾರ್ಫಿಡ್ ಇನ್‌ಪುಟ್‌ನಿಂದ ರಕ್ಷಣೆ)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## ಮಾಡ್ಯೂಲ್ ರಚನೆ

- `anydb/icode/lib`: ಪ್ರಧಾನ ಕೋಲ್ಮ್ ಆಧಾರಿತ ಡೈನರಿ ರನ್‌ಟೈಮ್ (`Encode`, `Decode`, `Out`, `IcodeError`, SIMD ಮತ್ತು ಸ್ಕ್ಯಾಲಾರ್ ಸಂಕೋಚನ ಡೀಕೋಡರ್‌ಗಳು)
- `anydb/icode/ast`: `moonbitlang/parser` ಆಧಾರಿತ `#icode.*` ಸಿಂಟ್ಯಾಕ್ಸ್ ಪಾರ್ಸಿಂಗ್ ಮತ್ತು ಕೋಡ್ ಜನರೇಟರ್ ಲೈಬ್ರರಿ
- `anydb/icode/icode-gen`: ಸ್ವತಂತ್ರ ಎಕ್ಸೆಕ್ಯೂಟಬಲ್ ಕೋಡ್ ಜನರೇಟರ್ ಟೂಲ್ `icode-gen`, ಸೋರ್ಸ್ ಕೋಡ್‌ನನ್ನು ಸ್ಕ್ಯಾನ್ ಮಾಡಿ `*.icode.mbt` ಉತ್ಪಾದಿಸುತ್ತದೆ

## ಪರ್ಫಾರ್ಮೆನ್ಸ್ ಮೌಲ್ಯಮಾಪಕ

`log`, `mesh`, `minecraft_savedata`, `mk48` ನಾಲ್ಕು ಲೇಖ್ಚ್‌ಗಳು ಆಧಾರದ ಮೇಲೆ, Native (Apple M2 Max) ಮತ್ತು Wasm-GC (moonrun release) ಗಳಲ್ಲಿ ಅಧಿಕೃತ `moonbitlang/protobuf` ಮತ್ತು `@json` ಗಳನ್ನು ಹೋಲಿಸಿ:

- `moonbitlang/protobuf` ಗೆ ಹೋಲಿಸಿದರೆ: ಡ್ಯುಯಲ್-ಟಾರ್ಗೆಟ್ ಸೀರಿಯಲೈಸೇಶನ್‌ನ ಜ್ಯಾಮಿತೀಯ ಸರಾಸರಿ ಥ್ರೂಪುಟ್ 16.5x ಹೆಚ್ಚಳ (Native 31.0x, Wasm-GC 8.8x), ಡೀಸೀರಿಯಲೈಸೇಶನ್ 10.8x ಹೆಚ್ಚಳ (Native 8.9x, Wasm-GC 13.0x), ಮೂಲ ಗಾತ್ರ 57.5% ಕಡಿಮೆ
- `core/json` ಗೆ ಹೋಲಿಸಿದರೆ: ಡ್ಯುಯಲ್-ಟಾರ್ಗೆಟ್ ಸೀರಿಯಲೈಸೇಶನ್‌ನ ಜ್ಯಾಮಿತೀಯ ಸರಾಸರಿ ಥ್ರೂಪುಟ್ 23.6x ಹೆಚ್ಚಳ (Native 33.1x, Wasm-GC 16.8x), ಡೀಸೀರಿಯಲೈಸೇಶನ್ 28.8x ಹೆಚ್ಚಳ (Native 26.7x, Wasm-GC 31.1x), ಮೂಲ ಗಾತ್ರ 87.6% ಕಡಿಮೆ

![MoonBit ಸೀರಿಯಲೈಸೇಶನ್ ಮತ್ತು ಡೀಸೀರಿಯಲೈಸೇಶನ್ ಥ್ರೂಪುಟ್ ಹೋಲಿಕೆ (Native ಮತ್ತು Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBit ಎನ್‌ಕೋಡಿಂಗ್ ಗಾತ್ರ ಹೋಲಿಕೆ (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
