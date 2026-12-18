# ihash

Rapida hash-, XOF- kaj saltinda-ŝlosilflua biblioteko, bazita sur AES-rondfunkcioj kaj multtavolaj SIMD-arbaj faldoj, kun konduto kongrua al la Rust-protokolo [ihash](https://github.com/u220/ihash); ĉiuj backend-celoj produktas biton identajn eligojn.

Por nativaj celoj oni uzas ARMv8 Crypto AES kaj x86_64 AVX-512 VAES / AES-NI (dum funkciado distribuita, kun skalara retropaŝo por procesoroj sen aparataj instrukcioj); por Wasm-celoj oni aktivigas SIMD128 VPERM AES; por Wasm-GC- kaj JS-celoj oni rulas T-Table AES sen heap-allocado; la biblioteko ofertas resumoĵojn de pluraj larĝoj, inkrementan hashadon per `Hasher` kaj `Stream`-ŝlosilfluan leganton subtenantan `seek` / `fork`.

## Uzaj ekzemploj

Enkonduku en `moon.pkg`:

```moonbit
import {
  "anydb/api/ihash",
}
```

Kalkulu resumoĵojn de pluraj bitlarĝoj, faru inkrementan skribadon kaj derivu determinan ŝlosilflon:

```moonbit
// Kalkulu samtempe 64-bitan kaj 256-bitan resumoĵojn
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// Inkremente skribu diversajn skalajn valorojn kaj bajtajn tranĉaĵojn fluoforme
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// Kreu ŝlosilflon, al kiu oni povas hazarde aliri per `seek` kaj kiu subtenas branĉadon per `fork`
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## Interfaca priskribo

### Resumoĵa kalkulado

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: ricevas senkopian `BytesView` kaj opcie indikatan `seed`, kaj kalkulas malgrand-endajn resumoĵojn de diversaj larĝoj
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: senkopia resumoĵa interfaco por `FixedArray[Byte]`

### Inkrementa skribado kaj fluaj ŝlosiloj

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## Rendimentaj testoj

${ ./bench.md }

La testfontkodo kaj la grafikiga skripto troviĝas ĉe [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench).
