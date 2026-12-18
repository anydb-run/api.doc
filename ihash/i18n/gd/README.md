# ihash

Leabharlann luath airson hashaighean, XOF, agus sruthan iuchair le comas-leanaidh, stèidhichte air falan-cuairte AES agus crìonadh craoibhe SIMD ioma-shreathach, le giùlan co-chòrdail ri protacal [ihash](https://github.com/u220/ihash) Rust; tha na bitichean-toraidh co-ionann aig gach cùl-taice.

Tha targaidhean Native a' cleachdadh ARMv8 Crypto AES agus x86_64 AVX-512 VAES / AES-NI (le sgaoileadh aig àm-ruith agus tilleadh gu scalar airson pròiseasaichean gun stiùiridhean cridhe); tha targaid Wasm a' cur SIMD128 VPERM AES an gnìomh; tha targaidhean Wasm-GC agus JS a' ruith AES T-Table gun leasachadh stac, a' toirt seachad beachdan-leathaich de dhiofar leudan, hashaighean mean-fhàsach `Hasher`, agus leughadair sruth iuchair `Stream` a tha a' toirt taic do `seek` / `fork`.

## Eisimpleir cleachdaidh

Cuir a-steach ann an `moon.pkg`:

```moonbit
import {
  "anydb/api/ihash",
}
```

Obraich a-mach beachdan-leathaich de dhiofar leudan-bit, sgrìobh mean-fhàsach, agus dèan sruth iuchair cinnteach:

```moonbit
// Obraich a-mach beachdan-leathaich 64-bit agus 256-bit aig an aon àm
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// Sgrìobh mean-fhàsach tro shruth de dhiofar scalaran agus sleamhnadan bait
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// Cruthaich sruth iuchair le comas suidheachadh air thuaiream (`seek`) agus earrannachadh (`fork`)
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## Mìneachadh nan eadar-aghaidhean

### Obrachadh a-mach beachdan-leathaich

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: gabhaidh iad `BytesView` gun lethbhreac agus, roghnach, `seed`, agus obrachaidh iad a-mach beachdan-leathaich little-endian de dhiofar leudan
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: eadar-aghaidhean beachdan-leathaich gun lethbhreac airson `FixedArray[Byte]`

### Sgrìobhadh mean-fhàsach agus iuchraich srutha

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## Deuchainn coileanaidh

${ ./bench.md }

Chithear an tùs-chòd deuchainn agus an sgript grafachaidh aig [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench).
