# icode/bench

MoonBit ಸರಣೀಕರಣ ಮಾನದಂಡ ಪರೀಕ್ಷಾ ಸಂಪುಟವು, ಒಂದೇ ಡೇಟಾಸೆಟ್ ಸಮೂಹದಲ್ಲಿ `icode`, `moonbitlang/protobuf` ಮತ್ತು ಪ್ರಮಾಣಿತ ಲೈಬ್ರರಿ `@json` ಗಳ ಕಾರ್ಯಕ್ಷಮತೆ ಮತ್ತು ಗಾತ್ರವನ್ನು ಹೋಲಿಕೆ ಮಾಡುತ್ತದೆ.

## ಪರೀಕ್ಷಾ ಡೇಟಾಸೆಟ್‌ಗಳು

- `log`: 10 ಸಾವಿರ ರಚಿತ ಪ್ರವೇಶ ಲಾಗ್‌ಗಳು
- `mesh`: 25 ಸಾವಿರ 3D ತ್ರಿಕೋನ ಶಿಖರ ಜಾಲಗಳು
- `minecraft_savedata`: 500 ಆಳವಾಗಿ ನೆಸ್ಟ್ ಆಗಿರುವ ಆಟಗಾರರ ಸೇವ್ ಡೇಟಾಗಳು
- `mk48`: 1000 ನೈಜ-ಸಮಯದ ಎಂಟಿಟಿ ಮತ್ತು ಭೂಪ್ರದೇಶ ನವೀಕರಣ ಫ್ರೇಮ್‌ಗಳು

## ಮೌಲ್ಯಮಾಪನ ನಿರ್ವಹಣೆ

Native ಮತ್ತು Wasm-GC ಅಡಿಯಲ್ಲಿ ಪ್ರತ್ಯೇಕವಾಗಿ release ಮಾನದಂಡ ಪರೀಕ್ಷೆಗಳನ್ನು ನಿರ್ವಹಿಸಿ:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

ಎಲ್ಲ ಎನ್‌ಕೋಡ್-ಡಿಕೋಡ್ ರೌಂಡ್-ಟ್ರಿಪ್ ಪರಿಶೀಲನೆಗಳು ಮತ್ತು `@bench` ಸ್ಮೋಕ್ ಪರೀಕ್ಷೆಗಳನ್ನು ನಿರ್ವಹಿಸಿ:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## ಕಾರ್ಯಕ್ಷಮತೆ ವಿಶ್ಲೇಷಣೆ ಮತ್ತು ಚಾರ್ಟ್ ರಚನೆ

Native Time Profiler ಹಾಟ್‌ಸ್ಪಾಟ್ ಮಾದರಿಗಳನ್ನು ಸಂಗ್ರಹಿಸಿ (macOS `xctrace`):

```bash
moon run --release --target native --profile icode/bench
```

Wasm-GC ಟೆಕ್ಸ್ಟ್ ಮಧ್ಯಂತರ ಕೋಡ್‌ನ್ನು (WAT) ರಫ್ತು ಮಾಡಿ ಇನ್‌ಲೈನಿಂಗ್ ಮತ್ತು ಬೌಂಡ್ಸ್ ಪರಿಶೀಲನೆಗಳನ್ನು ವಿಶ್ಲೇಷಿಸಿ:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

ಸ್ಥಳೀಯವಾಗಿ ಪೂರ್ವಾವಲೋಕನ ಮಾಡಿ ಅಥವಾ ಮೂರು ಲೈಬ್ರರಿಗಳ ಹೋಲಿಕೆ SVG ಚಾರ್ಟ್ ಅನ್ನು ಅಪ್‌ಲೋಡ್ ಮಾಡಿ ಮತ್ತು ಮೌಲ್ಯಮಾಪನ ದಾಖಲೆಯನ್ನು ನವೀಕರಿಸಿ:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
