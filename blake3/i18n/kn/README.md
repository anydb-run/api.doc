# blake3

BLAKE3 ಗಣಿತೀಯ ಹ್ಯಾಶ್ ಮತ್ತು ಚಂಕ್‌ಡ್ ಮರ್ಕಲ್ ಸಬ್‌ಟ್ರಿ ಪರಿಶೀಲನಾ ಲಿಬ್ರರಿ, ಇಂಟರ್ಫೇಸ್ ಮತ್ತು ವರ್ತನೆ Rust [b3_tree](https://github.com/u220/b3_tree) ಸ್ಪೆಸಿಫಿಕೇಶನ್‌ಗೆ ಸಂಪೂರ್ಣವಾಗಿ ಸುಸಂಗತ.

ಒಂದೇ ಬಾರಿ ಹ್ಯಾಶ್, ಸ್ಟ್ರೀಮಿಂಗ್ ಸ್ಥಿತಿಯ ಡೈಜೆಸ್ಟ್, XOF ಯಾವುದೇ ಉದ್ದದ ವಿಸ್ತಾರಿತ ಔಟ್‌ಪುಟ್, ಕೀಯೂಡ್ ಮೆಸೇಜ್ ಆಧಿಕೃತೀಕರಣ, ಸಂದರ್ಭ ಕೀ ಡಿರಿವೇಶನ್, ಪ್ರತಿ-ಚಂಕ್ ಸಬ್‌ಹ್ಯಾಶ್ ಕಾಲ್‌ಬ್ಯಾಕ್ ಮತ್ತು ಸ್ಟ್ರೀಮಿಂಗ್ ಚಂಕ್‌ಡ್ ಮರ್ಜ್‌ (`Merger`) ಅನ್ನು ಬೆಂಬಲಿಸುತ್ತದೆ; Native ಟಾರ್ಗೆಟ್‌ನಲ್ಲಿ ARMv8 NEON ಮತ್ತು x86_64 AVX-512F+BW / AVX2 ರನ್‌ಟೈಮ್ ಡಿಸ್ಪಾಚ್ C ಎಕ್ಸ್ಟೆನ್ಷನ್‌ಗಳನ್ನು ಸಕ್ರಿಯಗೊಳಿಸುತ್ತದೆ, Wasm ಟಾರ್ಗೆಟ್‌ನಲ್ಲಿ SIMD128 ಸಮಾನಾಂತರ ಸಂನಿಧಾನವನ್ನು ಸಕ್ರಿಯಗೊಳಿಸುತ್ತದೆ, Wasm-GC ಮತ್ತು JS ಟಾರ್ಗೆಟ್‌ಗಳಲ್ಲಿ ಶೂನ್ಯ-ವಿತಾನ ಸ್ಕೇಲರ್ ರೆಜಿಸ್ಟರ್ ಇಂಪ್ಲಿಮೆಂಟೇಶನ್ ಅನ್ನು ಚಾಲನೆ ಮಾಡುತ್ತದೆ.

## ಬಳಕೆ ಉದಾಹರಣೆ

`moon.pkg` ನಲ್ಲಿ ಪರಿಚಯಿಸಿ:

```moonbit
import {
  "anydb/api/blake3",
}
```

ಪ್ರಮಾಣಿತ ಡೈಜೆಸ್ಟ್, ಕೀಯೂಡ್ ಹ್ಯಾಶ್ ಮತ್ತು ಚಂಕ್‌ವಾರು ಸ್ಥಿತಿಯ ಮರ್ಜ್ ಲೆಕ್ಕಾಚಾರ:

```moonbit
// ಪ್ರಮಾಣಿತ ಒಂದೇ-ಬಾರಿ ಹ್ಯಾಶ್ ಮತ್ತು ಸ್ಲೈಸ್ ಹ್ಯಾಶ್
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// ಕೀ ಆಧಿಕೃತೀಕರಣ ಮತ್ತು ಸಂದರ್ಭ ಕೀ ಡಿರಿವೇಶನ್
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// ಒಂದೇ ಬಾರಿ ಪ್ರತಿ-ಚಂಕ್ ಸಬ್‌ಹ್ಯಾಶ್ ಔಟ್‌ಪುಟ್, ಬ್ರೇಕ್‌ಪಾಯಿಂಟ್ ರೆಸ್ಯೂಮ್ ಮತ್ತು ಚಂಕ್ ಪರಿಶೀಲನೆಗೆ ಬಳಕೆ
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// ಸ್ಥಾನಗಳಲ್ಲಿ ಪ್ರತ್ಯೇಕವಾಗಿ ಒಂದೇ ಡೇಟಾ ಚಂಕದ ಸಬ್‌ಹ್ಯಾಶ್ ಲೆಕ್ಕಿಸಿ, ನಂತರ ಕ್ರಮಾನುಸಾರವಾಗಿ ಮರ್ಜ್ ಮಾಡಿ ರೂಟ್ ಹ್ಯಾಶ್ ಪುನರ್ನಿರ್ಮಾಣ
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

ಸ್ಟ್ರೀಮಿಂಗ್ ಸ್ಥಿತಿಯ ಹ್ಯಾಶ್, ಪ್ರತಿ-ಚಂಕ್ ಸಬ್‌ಹ್ಯಾಶ್ ಕಾಲ್‌ಬ್ಯಾಕ್ ಮತ್ತು ಸ್ಟ್ರೀಮಿಂಗ್ ರೂಟ್ ಮರ್ಜ್:

```moonbit
// ಪ್ರಮಾಣಿತ ಸ್ಟ್ರೀಮಿಂಗ್ ರೈಟ್ ಮತ್ತು ವಿಸ್ತೃತ ಔಟ್‌ಪುಟ್ (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// ಸ್ಟ್ರೀಮಿಂಗ್ ರೈಟ್ ಮಾಡಿ ಮತ್ತು ಚಂಕ್ ಗಡಿಗಳಲ್ಲಿ ಸಬ್‌ಹ್ಯಾಶ್ ಕಾಲ್‌ಬ್ಯಾಕ್ ಪ್ರಚೋದಿಸಿ
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// ಸ್ಟ್ರೀಮಿಂಗ್ ಮರ್ಜರ್ ಬಳಸಿ ಕ್ರಮಾನುಸಾರವಾಗಿ ಸಬ್‌ಹ್ಯಾಶ್‌ಗಳನ್ನು ತಳ್ಳಿ ರೂಟ್ ಹ್ಯಾಶ್ ಪುನರ್ನಿರ್ಮಾಣ
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## ಇಂಟರ್ಫೇಸ್ ವಿವರ

### ಮೂಲ ಡೈಜೆಸ್ಟ್ ಮತ್ತು ಕೀ ಮೋಡ್

- `empty_hash()`: ಖಾಲಿ ಇನ್‌ಪುಟ್‌ಗೆ ಅನುರೂಪ ಪ್ರಮಾಣಿತ BLAKE3 ಡೈಜೆಸ್ಟ್ ಕಳಿಸುತ್ತದೆ
- `hash(data)`: `BytesView` ಡೇಟಾದ ಪ್ರಮಾಣಿತ ಡೈಜೆಸ್ಟ್ ಲೆಕ್ಕಿಸುತ್ತದೆ
- `hash_xof(data, out_len)`: ನಿರ್ದಿಷ್ಟ ಬೈಟ್ ಉದ್ದದ ವಿಸ್ತಾರಿಸಬಹುದಾದ ಔಟ್‌ಪುಟ್ ಡೈಜೆಸ್ಟ್ ಉತ್ಪಾದಿಸುತ್ತದೆ
- `keyed_hash(key, data)`: ಕೀ ಬಳಸಿ BLAKE3-MAC ಲೆಕ್ಕಿಸುತ್ತದೆ
- `derive_key(context, key_material)`: ಡೊಮೇನ್ ವಿಭಜನೆ ಸಂದರ್ಭ ಸ್ಟ್ರಿಂಗ್ ಆಧಾರದ ಮೇಲೆ ಕೀ ಡಿರಿವ್ ಮಾಡುತ್ತದೆ
- `hash_uint64_block(m0, ..., m15, block_len)`: ಮೆಸೇಜ್ ರೆಜಿಸ್ಟರ್‌ಗಳಲ್ಲಿ ಕಾರ್ಯರೂಪದ ಒಂದೇ ಚಂಕ ಮೇಲೆ ಶೂನ್ಯ-ವಿತಾನ ಸಂನಿಧಾನ ಮಾಡಿ ಸ್ಮಾಲ್-ಎಂಡಿಯನ್ ಮೊದಲ 64-ಬಿಟ್ ಪೂರ್ಣಸಂಖ್ಯೆಯನ್ನು ಕಳಿಸುತ್ತದೆ

### ಚಂಕ್ ಸಬ್‌ಟ್ರಿ ಮತ್ತು ಸಮಾನಾಂತರ ಮರ್ಜ್

- `hash_with(data, on_block, block_size?)`: 2‌ನ ಅಶ್ವಪರಮಾನ ಚಂಕ್ ಗಾತ್ರದಂತೆ ಪ್ರತಿ-ಚಂಕ್ `(offset, block_len, sub_hash)` ಔಟ್‌ಪುಟ್ ಮಾಡಿ ರೂಟ್ ಹ್ಯಾಶ್ ಕಳಿಸುತ್ತದೆ
- `hash_blocks(data, block_size?)`: `(root_hash, block_hashes)` ಟೂಪಲ್ ಕಳಿಸುತ್ತದೆ
- `part_hash(offset, is_only, data, block_size?)`: `offset` ಸಮತೂಕ ಸ್ಥಾನದಲ್ಲಿ ಒಂದೇ ಚಂಕ್ ಡೇಟಾದ ಸಬ್‌ಹ್ಯಾಶ್ ಪ್ರತ್ಯೇಕವಾಗಿ ಲೆಕ್ಕಿಸುತ್ತದೆ (ಒಟ್ಟು ಉದ್ದ ಒಂದು ಚಂಕಕ್ಕಿಂತ ಹೆಚ್ಚಿಲ್ಲದಿದ್ದರೆ `is_only = true` ಇಡಿ)
- `merge_root(hashes)`: ಕ್ರಮಾನುಸಾರದ ಪ್ರತಿ-ಚಂಕ್ ಸಬ್‌ಹ್ಯಾಶ್‌ಗಳನ್ನು ಒಂದೇ ಬಾರಿ ಮರ್ಜ್ ಮಾಡಿ ರೂಟ್ ಡೈಜೆಸ್ಟ್ ಪುನರ್ನಿರ್ಮಾಣ ಮಾಡುತ್ತದೆ
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()`, ಸ್ಟ್ರೀಮಿಂಗ್ ಸ್ಥಿತಿಯ ಮರ್ಜ್ ಸಬ್‌ಹ್ಯಾಶ್

### ಸ್ಟ್ರೀಮಿಂಗ್ ಸ್ಥಿತಿಯ ಗಣನೆ ಮತ್ತು ಸ್ಥಿರಾಂಕಗಳು

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: ವಿವಿಧ ರೀತಿಯ ಸ್ಟ್ರೀಮಿಂಗ್ ಹ್ಯಾಶರ್‌ಗಳನ್ನು ರಚಿಸಿ
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: ಸ್ಥಿತಿಯಾಗಿ `BytesView` ಡೇಟಾ ಒದಗಿಸಿ, ಡೈಜೆಸ್ಟ್ ಹೊರತೆಗೆಯಿ ಅಥವಾ ಸ್ಥಿತಿಯನ್ನು ಮರುಹೊಂದಿಸಿ
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: ಪ್ರಮಾಣಿತ ಉದ್ದ ಸ್ಥಿರಾಂಕಗಳು
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength`, `message()` ವಿಧಾನ ಒದಗಿಸುತ್ತದೆ

## ಪ್ರದರ್ಶನ ಮೌಲ್ಯಮಾಪನ

${ ./bench.md }

ಮೌಲ್ಯಮಾಪನ ಮೂಲ ಮತ್ತು ಚಿತ್ರಿಸುವ ಸ್ಕ್ರಿಪ್ಟ್ [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench) ನಲ್ಲಿ ವೀಕ್ಷಿಸಿ.
