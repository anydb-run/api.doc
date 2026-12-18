# ihash

Háhra hlykkjamyndunar-, XOF- og leitanlegur lyklastreymibiblía, byggð á AES-hjólföllum og marglaga SIMD-tréfellingu, sem samræmist atferli [ihash](https://github.com/u220/ihash) Rust-samningsins; öllir bakendamiðlunarmyndir skila sömu bitaúttaki.

Innfærð miðlunarmyndir notar ARMv8 Crypto AES og x86_64 AVX-512 VAES / AES-NI (dreifing við keyrslutíma, skalarútgáfa samhæfð örgjörvum án vélbúnaðarleiðbeininga), Wasm miðlunarmynd virkjar SIMD128 VPERM AES, Wasm-GC- og JS-miðlunarmyndir keyra T-Table AES án hleypisafnaðar, og bíblián býður hlykkjamyndir af mörgum bitbreiddum, `Hasher`-aukningargrýtingu og `Stream`-lyklastreymislestra sem styðja `seek` / `fork`.

## Dæmi um notkun

Innleiðingin í `moon.pkg`:

```moonbit
import {
  "anydb/api/ihash",
}
```

Reiknið hlykkjamyndir af mörgum bitbreiddum, skrifið í streymi í aukningum og leidið af ákveðnum lyklastreymi:

```moonbit
// Reiknið 64 bita og 256 bita hlykkjamynd í einu
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// Skrifið í streymi í aukningum með mörgum skalarum og bætisniptum
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// Búið til lyklastreymi sem hægt er að leita til (seek) og greina (fork)
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## Umskiptalýsing

### Hlykkjamyndun

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: taka á móti `BytesView` án afritunar og valfrjálsu `seed`, reikna hlykkjamyndir af mismunandi breiddum í litla-endaskipan
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: hlykkjamyndunarskipti án afritunar fyrir `FixedArray[Byte]`

### Aukningarskrif og streymislyklar

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## Afkastamælingar

${ ./bench.md }

Mælikóði og teikningarskriftur eru í [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench).
