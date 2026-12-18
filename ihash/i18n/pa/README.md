# ihash

AES ਰਾਊਂਡ ਫੰਕਸ਼ਨਾਂ ਅਤੇ ਬਹੁ-ਸ਼ਰਣੀ SIMD ਟ੍ਰੀ ਫੋਲਡਿੰਗ ’ਤੇ ਆਧਾਰਿਤ ਤੇਜ਼ ਹੈਸ਼ਿੰਗ, XOF ਅਤੇ ਜੰਪ-ਯੋਗ ਕੀ-ਸਟ੍ਰੀਮ ਲਾਇਬ੍ਰੇਰੀ; ਵਿਹਾਰ Rust [ihash](https://github.com/u220/ihash) ਪ੍ਰੋਟੋਕੋਲ ਨਾਲ ਮੇਲ ਖਾਂਦਾ ਹੈ, ਹਰੇਕ ਬੈਕਐਂਡ ਟਾਰਗੇਟ ਦਾ ਆਉਟਪੁੱਟ ਬਿੱਟ-ਤੌਰ ’ਤੇ ਇੱਕੋ ਜਿਹਾ ਹੈ।

Native ਟਾਰਗੇਟਾਂ ਲਈ ARMv8 Crypto AES ਅਤੇ x86_64 AVX-512 VAES / AES-NI ਦੀ ਵਰਤੋਂ ਕੀਤੀ ਗਈ ਹੈ (ਰਨਟਾਈਮ ਡਿਸਪੈਚਿੰਗ; ਸਕੇਲਰ ਫਿਲ-ਬੈਕ ਹਾਰਡਵੇਅਰ ਇੰਸਟ੍ਰਕਸ਼ਨਾਂ ਤੋਂ ਬਿਨਾਂ ਪ੍ਰੋਸੈਸਰਾਂ ਨਾਲ ਅਨੁਕੂਲ), Wasm ਟਾਰਗੇਟਾਂ ਲਈ SIMD128 VPERM AES ਚਾਲੂ ਹੈ, Wasm-GC ਅਤੇ JS ਟਾਰਗੇਟਾਂ ’ਤੇ ਜ਼ੀਰੋ-ਹੀਪ-ਐਲੋਕੇਸ਼ਨ T-Table AES ਚੱਲਦਾ ਹੈ। ਇਹ ਬਹੁ-ਚੌੜਾਈ ਸੰਖੇਪ, `Hasher` ਇੰਕ੍ਰੀਮੈਂਟਲ ਹੈਸ਼ਿੰਗ ਅਤੇ `seek` / `fork` ਦਾ ਸਮਰਥਨ ਕਰਨ ਵਾਲੇ `Stream` ਕੀ-ਸਟ੍ਰੀਮ ਰੀਡਰ ਪ੍ਰਦਾਨ ਕਰਦਾ ਹੈ।

## ਵਰਤੋਂ ਦੀ ਉਦਾਹਰਨ

`moon.pkg` ਵਿੱਚ ਸ਼ਾਮਲ ਕਰੋ:

```moonbit
import {
  "anydb/api/ihash",
}
```

ਵੱਖ-ਵੱਖ ਬਿੱਟ-ਚੌੜਾਈ ਦੇ ਸੰਖੇਪ ਗਿਣੋ, ਇੰਕ੍ਰੀਮੈਂਟਲ ਲਿਖਾਈ ਕਰੋ ਅਤੇ ਨਿਰਧਾਰਤ ਕੀ-ਸਟ੍ਰੀਮ ਪੈਦਾ ਕਰੋ:

```moonbit
// ਇੱਕੋ ਵਾਰੀ 64-ਬਿੱਟ ਅਤੇ 256-ਬਿੱਟ ਸੰਖੇਪ ਕੈਲਕੁਲੇਟ ਕਰੋ
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// ਵੱਖ-ਵੱਖ ਸਕੇਲਰਾਂ ਅਤੇ ਬਾਈਟ ਸਲਾਈਸਾਂ ਨੂੰ ਇੰਕ੍ਰੀਮੈਂਟਲ ਸਟ੍ਰੀਮ ਵਿੱਚ ਲਿਖੋ
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// seek (ਰੈਂਡਮ ਪੋਜ਼ਿਸ਼ਨਿੰਗ) ਅਤੇ fork (ਸ਼ਾਖਾ ਬੰਧਨ) ਦੇ ਸਮਰਥਨ ਵਾਲੀ ਕੀ-ਸਟ੍ਰੀਮ ਬਣਾਓ
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## ਇੰਟਰਫੇਸ ਵੇਰਵਾ

### ਸੰਖੇਪ ਗਣਨਾ

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: ਜ਼ੀਰੋ-ਕਾਪੀ `BytesView` ਅਤੇ ਵਿਕਲਪਿਕ `seed` ਲੈਂਦੇ ਹਨ, ਵੱਖ-ਵੱਖ ਚੌੜਾਈਆਂ ਦੇ ਲਿਟਲ-ਐਂਡੀਅਨ ਸੰਖੇਪ ਗਿਣਦੇ ਹਨ
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: `FixedArray[Byte]` ਲਈ ਜ਼ੀਰੋ-ਕਾਪੀ ਸੰਖੇਪ ਇੰਟਰਫੇਸ

### ਇੰਕ੍ਰੀਮੈਂਟਲ ਲਿਖਾਈ ਅਤੇ ਸਟ੍ਰੀਮ ਕੀ

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## ਪ੍ਰਦਰਸ਼ਨ ਮੁਲਾਂਕਣ

${ ./bench.md }

ਮੁਲਾਂਕਣ ਸੋਰਸ ਕੋਡ ਅਤੇ ਪਲਾਟਿੰਗ ਸਕ੍ਰਿਪਟ [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench) ਵਿੱਚ ਦੇਖੋ।
