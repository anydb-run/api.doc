# icode/bench

MoonBit ਸੀਰੀਅਲਾਈਜ਼ੇਸ਼ਨ ਬੈਂਚਮਾਰਕਿੰਗ ਸੂਟ, ਜੋ ਉਸੇ ਡੇਟਾਸੈੱਟ ਬੈਚ ਅਧੀਨ `icode`, `moonbitlang/protobuf` ਅਤੇ ਸਟੈਂਡਰਡ ਲਾਇਬ੍ਰੇਰੀ `@json` ਦਾ ਪ੍ਰਦਰਸ਼ਨ ਅਤੇ ਆਕਾਰ ਤੁਲਨਾ ਕਰਦਾ ਹੈ।

## ਟੈਸਟ ਡੇਟਾਸੈੱਟ

- `log`：10 ਹਜ਼ਾਰ ਸਟ੍ਰਕਚਰਡ ਐਕਸੈਸ ਲੌਗ
- `mesh`：25 ਹਜ਼ਾਰ 3D ਤ੍ਰਿਕੋਣ ਵਰਟੈਕਸ ਮੈਸ਼
- `minecraft_savedata`：500 ਡੂੰਘੇ ਨੈਸਟਿਡ ਪਲੇਅਰ ਸੇਵ ਡਾਟਾ
- `mk48`：1 ਹਜ਼ਾਰ ਰੀਅਲ-ਟਾਈਮ ਇੰਟਿਟੀ ਅਤੇ ਟੇਰੇਨ ਅੱਪਡੇਟ ਫਰੇਮ

## ਮੁਲਾਂਕਣ ਚਲਾਉਣਾ

Native ਅਤੇ Wasm-GC ਦੋਵਾਂ ਹੇਠ release ਬੈਂਚਮਾਰਕ ਵੱਖ-ਵੱਖ ਚਲਾਓ：

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

ਸਾਰੀਆਂ ਐਨਕੋਡ-ਡੀਕੋਡ ਰਾਊਂਡ-ਟ੍ਰਿਪ ਵੈਰੀਫਿਕੇਸ਼ਨ ਅਤੇ `@bench` ਸਮੋਕ ਟੈਸਟ ਚਲਾਓ：

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## ਪ੍ਰਦਰਸ਼ਨ ਪ੍ਰੋਫਾਈਲਿੰਗ ਅਤੇ ਚਾਰਟ ਜਨਰੇਸ਼ਨ

Native Time Profiler ਦੇ ਹਾਟਸਪਾਟ ਸੈਂਪਲ ਇਕੱਠੇ ਕਰੋ（macOS `xctrace`）：

```bash
moon run --release --target native --profile icode/bench
```

Wasm-GC ਟੈਕਸਟ ਇੰਟਰਮੀਡੀਏਟ ਕੋਡ（WAT）ਨਿਰਯਾਤ ਕਰਕੇ ਇਨਲਾਈਨਿੰਗ ਅਤੇ ਬਾਊਂਡਰੀ ਚੈੱਕ ਦਾ ਵਿਸ਼ਲੇਸ਼ਣ ਕਰੋ：

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

ਤਿੰਨ ਲਾਇਬ੍ਰੇਰੀਆਂ ਦੀ ਤੁਲਨਾ ਵਾਲੇ SVG ਚਾਰਟ ਨੂੰ ਲੋਕਲ ਪ੍ਰੀਵਿਊ ਜਾਂ ਅੱਪਲੋਡ ਕਰੋ ਅਤੇ ਮੁਲਾਂਕਣ ਦਸਤਾਵੇਜ਼ ਅਪਡੇਟ ਕਰੋ：

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
