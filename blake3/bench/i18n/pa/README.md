# blake3/bench

BLAKE3 ਕ੍ਰਿਪਟੋਗ੍ਰਾਫਿਕ ਹੈਸ਼ਿੰਗ ਅਤੇ ਬਲਾਕ ਵੰਡੀ ਸਬ-ਟ੍ਰੀ ਮਰਜ਼ ਕਾਰਗੁਜ਼ਾਰੀ ਬੈਂਚਮਾਰਕ ਸੂਟ, ਜੋ ਕ੍ਰਾਸ-ਟਾਰਗੇਟ ਥਰੋਊਪੁੱਟ ਮਾਪਦੀ ਹੈ ਅਤੇ ਅਧਿਕਾਰਤ Rust `blake3` ਅਤੇ `b3_tree` ਨਾਲ ਤੁਲਨਾਤਮਕ ਮੁਲਾਂਕਣ ਕਰਦੀ ਹੈ।

ਮੁੱਖ ਲਾਇਬ੍ਰੇਰੀ [blake3](https://github.com/anydb-run/api/tree/main/blake3) ਵਿੱਚ ਹੈ, ਜਨਰਲ ਬੈਂਚਮਾਰਕ ਟੂਲ [bench](https://github.com/anydb-run/api/tree/main/bench) ਵਿੱਚ ਦੇਖੋ।

## ਚਲਾਉਣ ਦਾ ਤਰੀਕਾ

Native ਜਾਂ Wasm-GC ਹੇਠ release ਬੈਂਚਮਾਰਕ ਚਲਾਓ (JSON ਮੈਟ੍ਰਿਕਸ ਆਉਟਪੁੱਟ):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Rust ਕੰਟਰੋਲ ਗਰੁੱਪ ਅਤੇ MoonBit ਕ੍ਰਾਸ-ਟਾਰਗੇਟ ਸੰਪੂਰਨ ਮੁਲਾਂਕਣ ਚਲਾਓ:

```bash
bun ./blake3/bench/script/run.js
```

ਲੋਕਲ ਪ੍ਰੀਵਿਊ ਜਾਂ ਤੁਲਨਾਤਮਕ SVG ਚਾਰਟ ਬਣਾਓ, ਅਤੇ ਹਾਟਸਪਾਟ ਸੈਂਪਲਿੰਗ ਅਤੇ WAT ਵਿਸ਼ਲੇਸ਼ਣ ਚਲਾਓ:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## ਮੁਲਾਂਕਣ ਆਈਟਮ

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: ਵੱਖੋ-ਵੱਖਰੇ ਇਨਪੁੱਟ ਸਕੇਲ ਹੇਠ `@blake3.hash` ਦਾ ਇੱਕ-ਵਾਰ ਸੰਖੇਪ ਥਰੋਊਪੁੱਟ
- `hash_blocks_4m`: ਵੱਡੇ ਬਲਾਕ ਪੇਲੋਡ ਉੱਤੇ `@blake3.hash_blocks` ਵੱਲੋਂ ਸਾਰੇ ਸਬ-ਬਲਾਕ ਹੈਸ਼ ਆਉਟਪੁੱਟ ਕਰਨ ਵਿੱਚ ਲੱਗਿਆ ਸਮਾਂ
- `merge_root`: ਸਬ-ਬਲਾਕ ਸੰਖੇਪ ਐਰੇ ਉੱਤੇ `@blake3.merge_root` ਵੱਲੋਂ Merkle ਟ੍ਰੀ ਮਰਜ਼ ਕਰਨ ਵਿੱਚ ਲੱਗਿਆ ਸਮਾਂ
