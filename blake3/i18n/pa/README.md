# blake3

BLAKE3 ਕ੍ਰਿਪਟੋਗ੍ਰਾਫਿਕ ਹੈਸ਼ ਅਤੇ ਬਲੌਕ ਮੈਰਕਿਲ ਸਬ-ਟ੍ਰੀ ਵੈਲੀਡੇਸ਼ਨ ਲਾਇਬਰੇਰੀ, ਇੰਟਰਫੇਸ ਅਤੇ ਵਿਵਹਾਰ Rust [b3_tree](https://github.com/u220/b3_tree) ਸਪੈਸਿਫਿਕੇਸ਼ਨ ਨਾਲ ਸੁਹਿਮਤ ਹੈ।

ਇੱਕ-ਸਮੇਂ ਦੇ ਹੈਸ਼, ਸਟ੍ਰੀਮਿੰਗ ਇੰਕ੍ਰੀਮੈਂਟਲ ਡਾਜਸਟ, XOF ਕਿਸੇ ਵੀ ਲੰਬਾਈ ਵਾਲੇ ਵਿਸਤ੍ਰਿਤ ਆਉਟਪੁੱਟ, ਕੀ ਖਬਰ ਪ੍ਰਮਾਣੀਕਰਨ, ਸੰਦਰਭ ਕੀ ਡੈਰੀਵੇਸ਼ਨ, ਹਰ ਬਲੌਕ ਦਾ ਉਪ-ਹੈਸ਼ ਕਾਲਬੈਕ ਅਤੇ ਸਟ੍ਰੀਮਿੰਗ ਬਲੌਕ ਮਰਜ਼ (`Merger`) ਦਾ ਸਮਰਥਨ; Native ਟਾਰਗੱਟ 'ਤੇ ARMv8 NEON ਅਤੇ x86_64 AVX-512F+BW / AVX2 ਰਨਟਾਈਮ ਡਿਸਪੈਚ C ਐਕਸਟੈਂਸ਼ਨ ਚਾਲੂ, Wasm ਟਾਰਗੱਟ 'ਤੇ SIMD128 ਸਮਾਂਤਰ ਸੰਖੋਕਨ ਚਾਲੂ, Wasm-GC ਅਤੇ JS ਟਾਰਗੱਟ 'ਤੇ ਜ਼ੀਰੋ-ਅਲੋਕੇਸ਼ਨ ਸਕੈਲਰ ਰਿਜਿਸਟਰ ਅਦਾਇੰਗ ਕੰਜ।

## ਵਰਤੋਂ ਦੀ ਉਦਾਹਰਨ

`moon.pkg` ਵਿੱਚ ਸ਼ਾਮਲ ਕਰੋ:

```moonbit
import {
  "anydb/api/blake3",
}
```

ਸਟੈਂਡਰਡ ਡਾਜਸਟ, ਕੀ ਹੈਸ਼ ਅਤੇ ਬਲੌਕ-ਅਧਾਰਿਤ ਇੰਕ੍ਰੀਮੈਂਟਲ ਮਰਜ਼ ਦੀ ਗਣਨਾ ਕਰੋ:

```moonbit
// ਮਿਆਰੀ ਇੱਕ-ਵਾਰੀ ਹੈਸ਼ ਅਤੇ ਸਲਾਈਸ ਹੈਸ਼
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// ਕੁੰਜੀ ਪ੍ਰਮਾਣੀਕਰਨ ਅਤੇ ਸੰਦਰਭ ਕੁੰਜੀ ਵਿਉਤਪੱਤੀ
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// ਇੱਕ-ਸਮੇਂ ਹਰ ਬਲੌਕ ਦਾ ਉਪ-ਹੈਸ਼ ਆਉਟਪੁੱਟ, ਬ੍ਰੇਕਪੁਆਇੰਟ ਰਿਜਿਊਮ ਅਤੇ ਬਲੌਕ ਵੈਲੀਡੇਸ਼ਨ ਲਈ
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// ਓਫ਼ਸੈਟ 'ਤੇ ਇੱਕੋ ਡਾਟਾ ਬਲੌਕ ਦਾ ਉਪ-ਹੈਸ਼ ਅਧਿਕਾਰਿਤ ਵਾਸਤਵਿਕ ਗਣਨਾ ਕਰੋ, ਫਿਰ ਕ੍ਰਮਬੱਧ ਮਰਜ਼ ਨਾਲ ਰੂਟ ਹੈਸ਼ ਔਰਬਿੰਦਾ ਕਰੋ
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

ਸਟ੍ਰੀਮਿੰਗ ਇੰਕ੍ਰੀਮੈਂਟਲ ਹੈਸ਼, ਹਰ ਬਲੌਕ ਦਾ ਉਪ-ਹੈਸ਼ ਕਾਲਬੈਕ ਅਤੇ ਸਟ੍ਰੀਮਿੰਗ ਰੂਟ ਮਰਜ਼:

```moonbit
// ਮਿਆਰੀ ਸਟ੍ਰੀਮਿੰਗ ਲਿਖਤ ਅਤੇ ਵਿਸਤ੍ਰਿਤ ਆਊਟਪੁੱਟ (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// ਸਟ੍ਰੀਮਿੰਗ ਲਿਖਤ ਅਤੇ ਬਲੌਕ ਸੀਮਾ 'ਤੇ ਉਪ-ਹੈਸ਼ ਕਾਲਬੈਕ ਟ੍ਰਿੱਗਰ
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// ਸਟ੍ਰੀਮਿੰਗ ਮਰਜ਼ਰ ਨਾਲ ਕ੍ਰਮਬੱਧ ਉਪ-ਹੈਸ਼ ਪੁਸ਼ ਕਰਕੇ ਰੂਟ ਹੈਸ਼ ਔਰਬਿੰਦਾ ਕਰੋ
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## ਇੰਟਰਫੇਸ ਵਿਵਰਣ

### ਬੁਨਿਆਦੀ ਡਾਇਜੈਸਟ ਅਤੇ ਕੁੰਜੀ ਮੋਡ

- `empty_hash()`：ਖਾਲੀ ਇਨਪੁੱਟ ਨਾਲ ਸੰਬੰਧਿਤ ਸਟੈਂਡਰਡ BLAKE3 ਡਾਜਸਟ ਵਾਪਸ ਕਰਦਾ ਹੈ
- `hash(data)`：`BytesView` ਦਾ ਸਟੈਂਡਰਡ ਡਾਜਸਟ ਗਿਣਦਾ ਹੈ
- `hash_xof(data, out_len)`: ਨਿਰਧਾਰਤ ਬਾਈਟ ਲੰਬਾਈ ਦਾ ਵਿਸਤਾਰਯੋਗ ਆਊਟਪੁੱਟ ਡਾਇਜੈਸਟ ਤਿਆਰ ਕਰਦਾ ਹੈ
- `keyed_hash(key, data)`：ਕੀ ਵਰਤ ਕੇ BLAKE3-MAC ਗਿਣਦਾ ਹੈ
- `derive_key(context, key_material)`：ਡੋਮੇਨ-ਅਲਗ ਸੰਦਰਭ ਸਤਰ ਤੋਂ ਕੀ ਔਰਬਿੰਦਾ ਕਰਦਾ ਹੈ
- `hash_uint64_block(m0, ..., m15, block_len)`：ਸੁਨੇਹਰ ਰਿਜਿਸਟਰ 'ਤੇ ਭਰੇ ਇੱਕ ਬਲੌਕ ਲਈ ਜ਼ੀਰੋ-ਅਲੋਕੇਸ਼ਨ ਸੰਖੋਕਨ ਚਾਲੂ ਕਰਦਾ ਹੈ ਅਤੇ ਲੀਟਲ-ਐਂਡਿਅਨ ਕ੍ਰਮ 'ਤੇ ਪਹਿਲੇ 64-ਬਿੱਟ ਅੰਕ ਵਾਪਸ ਕਰਦਾ ਹੈ

### ਬਲੌਕ ਸਬ-ਟ੍ਰੀ ਅਤੇ ਸਮਾਂਤਰ ਮਰਜ਼

- `hash_with(data, on_block, block_size?)`：2 ਦੇ ਘਾਤ ਅਧਾਰਿਤ ਬਲੌਕ ਸਾਈਜ਼ ਨਾਲ ਹਰ ਬਲੌਕ `(offset, block_len, sub_hash)` ਆਉਟਪੁੱਟ ਕਰਦਾ ਹੈ ਅਤੇ ਰੂਟ ਹੈਸ਼ ਵਾਪਸ ਕਰਦਾ ਹੈ
- `hash_blocks(data, block_size?)`：`(root_hash, block_hashes)` ਟਿਊਪਲ ਵਾਪਸ ਕਰਦਾ ਹੈ
- `part_hash(offset, is_only, data, block_size?)`：`offset` ਆਲੀਆਂ ਸਥਿਤੀ 'ਤੇ ਇੱਕ ਬਲੌਕ ਡਾਟਾ ਦਾ ਉਪ-ਹੈਸ਼ ਅਧਿਕਾਰਿਤ ਗਿਣਦਾ ਹੈ (ਕੁੱਲ ਲੰਬਾਈ ਇੱਕ ਬਲੌਕ ਨਾਲੋਂ ਵੱਡੀ ਨਾ ਹੋਵੇ ਤਾਂ `is_only = true` ਸੈੱਟ ਕਰੋ)
- `merge_root(hashes)`：ਕ੍ਰਮਬੱਧ ਹਰ ਬਲੌਕ ਦੇ ਉਪ-ਹੈਸ਼ ਨੂੰ ਇੱਕ-ਸਮੇਂ ਮਰਜ਼ ਕਰਕੇ ਰੂਟ ਡਾਜਸਟ ਔਰਬਿੰਦਾ ਕਰਦਾ ਹੈ
- `Merger`：`Merger()`、`push(sub_hash)`、`finalize()`、`reset()`、`count()`、`is_empty()`，ਸਟ੍ਰੀਮਿੰਗ ਇੰਕ੍ਰੀਮੈਂਟਲ ਉਪ-ਹੈਸ਼ ਮਰਜ਼

### ਸਟ੍ਰੀਮਿੰਗ ਇਨਕ੍ਰਿਮੈਂਟਲ ਗਣਨਾ ਅਤੇ ਸਥਿਰਾਂਕ

- `Hasher(block_size?)`、`Hasher::keyed(key, block_size?)`、`Hasher::derive_key(context, block_size?)`、`Hasher::with_callback(on_block, block_size?)`：ਕਿਸੇ ਵੀ ਕਿਸਮ ਦੇ ਸਟ੍ਰੀਮਿੰਗ ਹੈਸ਼ਰ ਬਣਾਉਂਦੇ ਹਨ
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`：ਇੰਕ੍ਰੀਮੈਂਟਲ ਤੌਰ 'ਤੇ `BytesView` ਡਾਟਾ ਜੋੜੋ, ਡਾਜਸਟ ਖਿੱਚੋ ਜਾਂ ਅਵਸਥਾ ਰੀਸੈੱਟ ਕਰੋ
- `OUT_LEN`、`KEY_LEN`、`CHUNK_LEN`、`MIN_SIZE`：ਸਟੈਂਡਰਡ ਲੰਬਾਈ ਕੰਸਟੈਂਟ
- `Blake3Error`：`InvalidBlockSize`、`InvalidOffset`、`InvalidLength`，`message()` ਵਿਧੀ ਪ੍ਰਦਾਨ ਕਰਦਾ ਹੈ

## ਕਾਰਗੁਜ਼ਾਰੀ ਮੁਲਾਂਕਣ

${ ./bench.md }

ਬੈਂਚਮਾਰਕ ਸੋਰਸ ਕੋਡ ਅਤੇ ਡ੍ਰਾਇੰਗ ਸਕ੍ਰਿਪਟ ਲਈ [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench) ਦੇਖੋ।
