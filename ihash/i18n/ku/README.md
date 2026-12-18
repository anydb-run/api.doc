# ihash

Pirtûkxaneyeke bilez a hash, XOF û herikîna mifteyê ya bi derbasbûnê, li ser fonksiyona dorê ya AES û komkirina darî ya SIMD-ya gelek-qatî ava bûye; tevgera wê bi protokola Rust [ihash](https://github.com/u220/ihash) re li hev tê û di hemû armancên paşve de encamên bitî yên yekreng derdixe.

Ji bo armancên Native, Crypto AES-a ARMv8 û x86_64 AVX-512 VAES / AES-NI tên bikaranîn (di dema xebitandinê de tên belavkirin; ji bo pêvajokarên bê fermanên hardwareyî paşveçûna skaler heye). Ji bo Wasm, SIMD128 VPERM AES tê çalak kirin; ji bo Wasm-GC û JS, T-Table AES-a bê veqetandina heapê dixebite. Xulasayên bi firehiyên cuda, `Hasher`-a hashkirina zêdekirî û xwendekarên herikîna mifteyê yên `Stream` ku `seek` / `fork` piştgirî dikin, pêşkêş dike.

## Mînakên bikaranînê

Di `moon.pkg` de biceribînin:

```moonbit
import {
  "anydb/api/ihash",
}
```

Xulasayên bi firehiyên cuda hesab bikin, bi awayê herikînê zêde binivîsin û herikîna mifteyê ya diyarkirî derxin:

```moonbit
// Bi carekê xulasayên 64-bitî û 256-bitî hesab bikin
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// Bi awayê herikînê zêde binivîsin, bi skalerên cuda û parçeyên bytean
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// Herikîna mifteyê ya ku dikare bi rastî were cihgirtin (seek) û şaxkirin (fork) ava bikin
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## Ravekirina navberan

### Hesabkirina xulasayê

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: `BytesView`-a bê-koopî werdigirin û dikarin `seed` diyar bikin; xulasayên little-endian bi firehiyên cuda hesab dikin
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: Navberên xulasayê yên bê-koopî ji bo `FixedArray[Byte]`

### Nivîsandina zêdekirî û herikîna mifteyê ya herikbar

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## Nirxandina performansê

${ ./bench.md }

Koda çavkanî ya nirxandinê û skriptên xêzkirinê li [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench) hene.
