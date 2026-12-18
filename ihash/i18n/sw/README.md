# ihash

Maktaba ya kasi ya hashi, XOF na mtiririko wa funguo unaoweza kurukwa, inayotegemea fanksheni za mzunguko za AES na upangaji wa miti ya SIMD ya tabaka kadhaa; inafuata utendaji wa protokoli ya Rust [ihash](https://github.com/u220/ihash), huku malengo yote ya nyuma yakitoa biti sawa.

Malengo ya Native hutumia ARMv8 Crypto AES na x86_64 AVX-512 VAES / AES-NI (hugawanywa wakati wa uendeshaji, toleo la scalar likirudi nyuma ili kuendana na vichakatazi visivyo na maelekezo ya vifaa); malengo ya Wasm hutumia SIMD128 VPERM AES, huku malengo ya Wasm-GC na JS yakitekeleza T-Table AES bila ugawaji wa heap. Inatoa michanganyiko ya upana mbalimbali, `Hasher` kwa hashi ya ongezeko, na msomaji wa mtiririko wa funguo wa `Stream` unaounga mkono `seek` / `fork`.

## Mfano wa matumizi

Ingiza katika `moon.pkg`:

```moonbit
import {
  "anydb/api/ihash",
}
```

Hesabu michanganyiko ya upana mbalimbali, andika kwa ongezeko, na toka mtiririko wa funguo ulioamuliwa:

```moonbit
// Hesabu michanganyiko ya biti 64 na 256 kwa wakati mmoja
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// Andika kwa mtiririko wa ongezeko aina mbalimbali za scalar na vipande vya byte
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// Unda mtiririko wa funguo unaoweza kufikiwa nasibu (seek) na kugawanywa (fork)
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## Maelezo ya kiolesura

### Hesabu ya michanganyiko

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: hupokea `BytesView` isiyo na nakala na, kwa hiari, `seed`, kisha huhesabu michanganyiko ya upana tofauti kwa mfumo wa little-endian
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: kiolesura cha michanganyiko isiyo na nakala kilicholenga `FixedArray[Byte]`

### Uandikaji wa ongezeko na mtiririko wa funguo

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## Tathmini ya utendaji

${ ./bench.md }

Msimbo wa tathmini na skripti za kuchora picha ziko katika [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench).
