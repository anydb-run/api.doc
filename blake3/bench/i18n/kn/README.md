# blake3/bench

BLAKE3 ಕ್ರಿಪ್ಟೋಗ್ರಾಫಿಕ್ ಹ್ಯಾಶ್ ಮತ್ತು ಬ್ಲಾಕ್-ಸಬ್‌ಟ್ರೀ ವಿಲೀನದ ಕಾರ್ಯಕ್ಷಮತಾ ಮಾನದಂಡ ಸಂಗ್ರಹ; ಗುರಿಗಳ ನಡುವಿನ ಥ್ರೂಪುಟ್ ಅನ್ನು ಅಳೆಯುತ್ತದೆ ಮತ್ತು ಅಧಿಕೃತ Rust `blake3` ಹಾಗೂ `b3_tree` ಜೊತೆ ಹೋಲಿಕೆ ಮಾಡುತ್ತದೆ.

ಮುಖ್ಯ ಲೈಬ್ರರಿ [blake3](https://github.com/anydb-run/api/tree/main/blake3) ನಲ್ಲಿದೆ; ಸಾಮಾನ್ಯ ಬೆಂಚ್‌ಮಾರ್ಕ್ ಸಾಧನಗಳನ್ನು [bench](https://github.com/anydb-run/api/tree/main/bench) ನಲ್ಲಿ ನೋಡಿ.

## ನಡೆಸುವ ವಿಧಾನ

Native ಅಥವಾ Wasm-GC ಅಡಿಯಲ್ಲಿ release ಬೆಂಚ್‌ಮಾರ್ಕ್ ಅನ್ನು ನಡೆಸಿ (JSON ಮೆಟ್ರಿಕ್‌ಗಳನ್ನು ಔಟ್‌ಪುಟ್ ಮಾಡುತ್ತದೆ):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Rust ನಿಯಂತ್ರಣ ಗುಂಪು ಮತ್ತು MoonBit ಗುರಿ-ಅಂತರಸಂಯೋಜಿತ ಮೌಲ್ಯಮಾಪನವನ್ನು ನಡೆಸಿ:

```bash
bun ./blake3/bench/script/run.js
```

ಸ್ಥಳೀಯವಾಗಿ ಪೂರ್ವವೀಕ್ಷಣೆ ಮಾಡಿ ಅಥವಾ ಹೋಲಿಕೆ SVG ಚಾರ್ಟ್‌ಗಳನ್ನು ರಚಿಸಿ; ಹಾಟ್‌ಸ್ಪಾಟ್ ಸ್ಯಾಂಪ್ಲಿಂಗ್ ಮತ್ತು WAT ವಿಶ್ಲೇಷಣೆಯನ್ನೂ ನಡೆಸಿ:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## ಮೌಲ್ಯಮಾಪನ ವಿಷಯಗಳು

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: ವಿಭಿನ್ನ ಇನ್‌ಪುಟ್ ಗಾತ್ರಗಳಲ್ಲಿ `@blake3.hash` ನ ಒಂದು ಸಾರಾಂಶದ ಥ್ರೂಪುಟ್
- `hash_blocks_4m`: ದೊಡ್ಡ ಪೇಲೋಡ್‌ಗಳಲ್ಲಿ `@blake3.hash_blocks` ಎಲ್ಲ ಉಪಬ್ಲಾಕ್ ಹ್ಯಾಶ್‌ಗಳನ್ನು ಔಟ್‌ಪುಟ್ ಮಾಡಲು ತೆಗೆದುಕೊಳ್ಳುವ ಸಮಯ
- `merge_root`: ಉಪಬ್ಲಾಕ್ ಸಾರಾಂಶಗಳ ಸರಣಿಯ ಮೇಲೆ `@blake3.merge_root` Merkle ಟ್ರೀ ವಿಲೀನವನ್ನು ನಿರ್ವಹಿಸಲು ತೆಗೆದುಕೊಳ್ಳುವ ಸಮಯ
