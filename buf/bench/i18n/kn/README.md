# buf/bench

ಉನ್ನತ ಕಾರ್ಯಕ್ಷಮತೆಯ ಬೈಟ್ ಬಫರ್ ಮತ್ತು ಶೂನ್ಯ-ಕಾಪಿ ಸ್ಕ್ಯಾನಿಂಗ್ ಬೆನ್ಚ್‌ಮಾರ್ಕ್ ಸೂಟ್, [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` ಮತ್ತು `ReadBuf`) ಅನ್ನು ಸ್ಟ್ಯಾಂಡರ್ಡ್ ಲೈಬ್ರರಿಯ `@buffer.Buffer`, `BytesView` ಮತ್ತು ಸ್ಕೇಲರ್ ಪಾರ್ಸಿಂಗ್ ಐಮ್‌ಪ್ಲಮೆಂಟೇಶನ್‌ಗಳೊಂದಿಗೆ ಹೋಲಿಸುತ್ತದೆ.

## ಚಾಲನಾ ವಿಧಾನ

Native ಅಥವಾ Wasm-GC ಅಡಿಯಲ್ಲಿ release ಬೆನ್ಚ್‌ಮಾರ್ಕ್ ಅನ್ನು ಚಾಲನೆ ಮಾಡಿ:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

ಬೆನ್ಚ್‌ಮಾರ್ಕ್ ಸ್ಕ್ರಿಪ್ಟ್‌ನ ಮೂಲಕ ಚಾಲನೆ ಮಾಡಿ ಹೋಲಿಕೆ ಗ್ರಾಫ್‌ಗಳನ್ನು ಅಥವಾ ಪ್ರೊಫೈಲಿಂಗ್ ಹಾಟ್‌ಸ್ಪಾಟ್‌ಗಳನ್ನು ಔಟ್‌ಪುಟ್ ಮಾಡಿ:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## ಮೌಲ್ಯಮಾಪನ ಯೋಜನೆಗಳು

- `push_u32_le_4k` / `push_u64_le_4k`: ಲಿಟಲ್-ಎಂಡಿಯನ್ 32-ಬಿಟ್ ಮತ್ತು 64-ಬಿಟ್ ಅನ್‌ಸೈನ್ಡ್ ಪೂರ್ಣಾಂಕಗಳ ಬ್ಯಾಚ್ ಬರಹ
- `push_bytes_64k` / `push_utf8_4k`: ದೊಡ್ಡ ಬೈಟ್ ಸ್ಲೈಸ್‌ಗಳ ಸೇರಿಕೆ ಮತ್ತು ASCII/UTF-8 ಸ್ಟ್ರಿಂಗ್ ಎನ್‌ಕೋಡಿಂಗ್ ಬರಹ
- `frame_mux_4k`: ಲೆಂಗ್ತ್ ಬ್ಯಾಕ್‌ಫಿಲ್ (`patch_uint32_le`) ಇರುವ ಮಲ್ಟಿ-ಫ್ರೇಮ್ ಬೈನರಿ ಪ್ಯಾಕೆಟ್ ಮಲ್ಟಿಪ್ಲೆಕ್ಸಿಂಗ್ ಬರಹ
- `find_byte_4k` / `find_crlf_4k`: `ReadBuf` ಏಕ-ಬೈಟ್ (`\n`) ಮತ್ತು ನವ್-ಲೈನ್ (`\r\n`) ಹೆಚ್ಚು-ವೇಗದ ಸ್ಕ್ಯಾನಿಂಗ್
- `parse_i64_64x18`: `ReadBuf::parse_ascii_int64` ಮೂಲಕ ASCII ದಶಮಲ ಪೂರ್ಣಾಂಕಗಳ ಬ್ಯಾಚ್ ವಿಶ್ಲೇಷಣೆ
