# ihash

AES ರೌಂಡ್ ಫಂಕ್ಷನ್‌ಗಳು ಮತ್ತು ಬಹು-ಪದರ SIMD ವೃಕ್ಷಾಕಾರದ ಫೋಲ್ಡಿಂಗ್ ಆಧಾರಿತ ಹೈ-ಸ್ಪೀಡ್ ಹ್ಯಾಶ್, XOF ಮತ್ತು ಜಂಪ್-ಸಾಧ್ಯ ಕೀ-ಸ್ಟ್ರೀಮ್ ಲೈಬ್ರರಿ; Rust [ihash](https://github.com/u220/ihash) ಪ್ರೋಟೋಕಾಲ್‌ಗೆ ಅನುಗುಣವಾಗಿ ವರ್ತಿಸುತ್ತದೆ, ಪ್ರತಿಯೊಂದು ಬ್ಯಾಕೆಂಡ್ ಗುರಿಯ ಔಟ್‌ಪುಟ್ ಬಿಟ್‌ಗಳು ಒಂದೇ ಆಗಿರುತ್ತವೆ.

Native ಗುರಿಗಳು ARMv8 Crypto AES ಮತ್ತು x86_64 AVX-512 VAES / AES-NI ಅನ್ನು ಬಳಸುತ್ತವೆ (ರನ್‌ಟೈಮ್‌ನಲ್ಲಿ ವಿತರಣೆ; ಹಾರ್ಡ್‌ವೇರ್ ಸೂಚನೆಗಳಿಲ್ಲದ ಪ್ರೊಸೆಸರ್‌ಗಳಿಗೆ ಸ್ಕೇಲರ್ ಫಾಲ್‌ಬ್ಯಾಕ್), Wasm ಗುರಿಗಳು SIMD128 VPERM AES ಅನ್ನು ಸಕ್ರಿಯಗೊಳಿಸುತ್ತವೆ, Wasm-GC ಮತ್ತು JS ಗುರಿಗಳು ಶೂನ್ಯ-ಹೀಪ್-ಅಲೋಕೇಷನ್ T-Table AES ಅನ್ನು ಚಾಲನೆ ಮಾಡುತ್ತವೆ; ಬಹು-ಅಗಲ ಸಾರಾಂಶಗಳು, `Hasher` ಇನ್‌ಕ್ರಿಮೆಂಟಲ್ ಹ್ಯಾಶಿಂಗ್ ಮತ್ತು `seek` / `fork` ಅನ್ನು ಬೆಂಬಲಿಸುವ `Stream` ಕೀ-ಸ್ಟ್ರೀಮ್ ರೀಡರ್‌ಗಳನ್ನು ಒದಗಿಸುತ್ತದೆ.

## ಬಳಕೆ ಉದಾಹರಣೆ

`moon.pkg` ನಲ್ಲಿ ಆಮದು ಮಾಡಿಕೊಳ್ಳಿ:

```moonbit
import {
  "anydb/api/ihash",
}
```

ವಿವಿಧ ಬಿಟ್-ಅಗಲದ ಸಾರಾಂಶಗಳನ್ನು ಲೆಕ್ಕಹಾಕಿ, ಇನ್‌ಕ್ರಿಮೆಂಟಲ್ ಬರಹ ಮತ್ತು ನಿರ್ಧಾರಾತ್ಮಕ ಕೀ-ಸ್ಟ್ರೀಮ್‌ಗಳನ್ನು ವ್ಯುತ್ಪಾದಿಸಿ:

```moonbit
// ಒಂದೇ ಸಲದಲ್ಲಿ 64-ಬಿಟ್ ಮತ್ತು 256-ಬಿಟ್ ಸಾರಾಂಶಗಳನ್ನು ಲೆಕ್ಕಹಾಕಿ
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// ವಿವಿಧ ಸ್ಕೇಲರ್‌ಗಳು ಮತ್ತು ಬೈಟ್ ಸ್ಲೈಸ್‌ಗಳನ್ನು ಇನ್‌ಕ್ರಿಮೆಂಟಲ್ ಸ್ಟ್ರೀಮ್ ಮಾಡಿ ಬರೆಯಿರಿ
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// ಯಾದೃಚ್ಛಿಕ ಸ್ಥಾನ ನಿರ್ದಿಷ್ಟಪಡಿಸಬಹುದಾದ (seek) ಮತ್ತು ಶಾಖೆ ಮಾಡಬಹುದಾದ (fork) ಕೀ-ಸ್ಟ್ರೀಮ್‌ಗಳನ್ನು ಸೃಷ್ಟಿಸಿ
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## ಇಂಟರ್‌ಫೇಸ್ ವಿವರಣೆ

### ಸಾರಾಂಶ ಲೆಕ್ಕಾಚಾರ

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: ಕ್ಲೋನ್-ರಹಿತ `BytesView` ಅನ್ನು ಸ್ವೀಕರಿಸಿ, ಐಚ್ಛಿಕವಾಗಿ `seed` ಅನ್ನು ನಿರ್ದಿಷ್ಟಪಡಿಸಿ, ವಿವಿಧ ಅಗಲದ little-endian ಸಾರಾಂಶಗಳನ್ನು ಲೆಕ್ಕಹಾಕುತ್ತದೆ
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: `FixedArray[Byte]` ಗಾಗಿ ಕ್ಲೋನ್-ರಹಿತ ಸಾರಾಂಶ ಇಂಟರ್‌ಫೇಸ್

### ಇನ್‌ಕ್ರಿಮೆಂಟಲ್ ಬರಹ ಮತ್ತು ಸ್ಟ್ರೀಮ್ ಕೀಗಳು

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## ಕಾರ್ಯಕ್ಷಮತೆ ಮೌಲ್ಯಮಾಪನ

${ ./bench.md }

ಮೌಲ್ಯಮಾಪನದ ಮೂಲಕೋಡ್ ಮತ್ತು ಚಾರ್ಟ್ ಸ್ಕ್ರಿಪ್ಟ್‌ಗಳನ್ನು [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench) ನಲ್ಲಿ ನೋಡಿ.
