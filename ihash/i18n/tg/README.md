# ihash

Китоби хешкунии баландсуръат, XOF ва ҷараёни калидии бо имкони ҷӯйдан, ки бар асоси функсияҳои даврии AES ва таҳшини дарахтшакли чандқабатаи SIMD сохта шудааст; рафтораш ба протоколи Rust [ihash](https://github.com/u220/ihash) мутобиқ буда, баромади битии ҳамаи ҳадафҳои бэкэнд яксон аст.

Барои ҳадафҳои Native аз AES-и Crypto-и ARMv8 ва AVX-512 VAES / AES-NI-и x86_64 истифода мешавад (тақсимот дар вақти иҷро; барои протсессорҳои бе дастури сахтафзорӣ ба усули скалярӣ бармегардад); ҳадафи Wasm SIMD128 VPERM AES-ро фаъол мекунад; ҳадафҳои Wasm-GC ва JS AES-и T-Table-ро бе ҷудокунии тӯй иҷро мекунанд. Китоб хулосаҳои паҳноҳои гуногун, хешкунии иловагии `Hasher` ва хонандаи ҷараёни калидии `Stream`-ро бо дастгирии `seek` / `fork` пешниҳод мекунад.

## Мисоли истифода

Дар `moon.pkg` ворид кунед:

```moonbit
import {
  "anydb/api/ihash",
}
```

Хулосаҳои паҳноҳои гуногунро ҳисоб кардан, навиштани иловагӣ ва ҳосилкунии ҷараёни калидии муайян:

```moonbit
// Якбора хулосаҳои 64-битӣ ва 256-битиро ҳисоб кардан
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// Навиштани ҷараёнӣ-иловии қиматҳои скалярии гуногун ва буришҳои байтӣ
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// Сохтани ҷараёни калидие, ки ҷойгиршавии тасодуфӣ (seek) ва шохатавлӣ (fork) дорад
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## Шарҳи интерфейсҳо

### Ҳисобкунии хулоса

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: `BytesView`-и бе нусхабардориро қабул карда, `seed`-ро интихобӣ муайян намуда метавонанд ва хулосаҳои little-endian-и паҳноҳои гуногунро ҳисоб кунанд
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: интерфейсҳои хулосакунии бе нусхабардорӣ барои `FixedArray[Byte]`

### Навиштани иловагӣ ва ҷараёни калидии ҷараёнӣ

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## Арзёбии самаранокӣ

${ ./bench.md }

Коди манбаии арзёбӣ ва скрипти тасвиркашӣ дар [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench) ҷойгиранд.
