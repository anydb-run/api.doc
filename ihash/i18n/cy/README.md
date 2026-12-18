# ihash

Llyfrgell ffrwd allwedd cyflym ar gyfer hashio, XOF a chlicio ymlaen, yn seiliedig ar ffwythiant cylch AES a phlygu coed SIMD amlhaen, sy'n cydymffurfio â phrotocol [ihash](https://github.com/u220/ihash) Rust ac yn cynhyrchu allbynnau bit cyson ar draws pob targed cefndir.

Ar gyfer targedau Native, defnyddir ARMv8 Crypto AES a x86_64 AVX-512 VAES / AES-NI (caiff eu dosbarthu ar adeg rhedeg, gyda dadfeilio sgalar ar gyfer proseswyr heb gyfarwyddiadau caledwedd); ar gyfer targed Wasm, mae SIMD128 VPERM AES yn cael ei actifadu; ar gyfer targedau Wasm-GC a JS, mae T-Table AES heb alogeiddio stac yn rhedeg. Mae'n darparu crynodebau o amrywiol ledrau, hashio cynyddol drwy `Hasher`, a darllenydd ffrwd allwedd `Stream` sy'n cefnogi `seek` / `fork`.

## Enghraifft o ddefnydd

Yn `moon.pkg`, ymgorfforwch:

```moonbit
import {
  "anydb/api/ihash",
}
```

Cyfrifwch grynnodebau o amrywiol ledrau bit, ysgrifennwch yn gynyddol, a deilliwch ffrwd allwedd ddiffiniol:

```moonbit
// Cyfrifwch grynnodebau 64-bit a 256-bit mewn un tro
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// Ysgrifennwch yn ffrwdol ac yn gynyddol amrywiol sgalarau a darnau baitiau
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// Creu ffrwd allwedd y gellir ei lleoli'n ar hap (seek) a'i ffrwytho (fork)
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## Esboniad o'r rhyngwyneb

### Cyfrifo crynodebau

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: derbyn `BytesView` heb gopïo, gyda `seed` ddewisol, a chyfrifo crynodebau o ledrau gwahanol mewn trefn little-endian
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: rhyngwyneb crynodeb heb gopïo ar gyfer `FixedArray[Byte]`

### Ysgrifennu cynyddol a ffrwd allwedd ffrwdol

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## Gwerthusiad perfformiad

${ ./bench.md }

Gweler [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench) am y cod adolygu a'r sgriptiau diagram.
