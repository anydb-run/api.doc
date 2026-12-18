# ihash

Rychlá knihovna pro hašování, XOF a skokově přístupné klíčové proudy založená na AES kolech a vícevrstvého SIMD stromového skládání; chování odpovídá protokolu Rust [ihash](https://github.com/u220/ihash) a všechny back-end cíle produkují bitově shodný výstup.

Cíle Native využívají ARMv8 Crypto AES a x86_64 AVX-512 VAES / AES-NI (dispenzování v době běhu, skalární fallback pro procesory bez hardwarových instrukcí), cíle Wasm aktivují SIMD128 VPERM AES, cíle Wasm-GC a JS běží T-Table AES bez alokace na haldě. Nabízí součty více šířek, inkrementální hašování `Hasher` a čtečku klíčových proudů `Stream` podporující `seek` / `fork`.

## Příklady použití

Importujte do `moon.pkg`:

```moonbit
import {
  "anydb/api/ihash",
}
```

Vypočítejte součty různých bitových šířek, provádějte inkrementální zápis a odvozujte deterministické klíčové proudy:

```moonbit
// Jednorázově vypočítat 64bitový a 256bitový součet
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// Inkrementálně zapisovat do proudu různé skaláry a řezky bajtů
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// Vytvořit klíčový proud umožňující náhodný přístup (seek) a větvení (fork)
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## Popis rozhraní

### Výpočet součtu

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: přijímají `BytesView` bez kopírování a volitelný `seed`, vypočítávají little-endian součty různých šířek
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: rozhraní pro výpočet součtu bez kopírování pro `FixedArray[Byte]`

### Inkrementální zápis a proudové klíče

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## Hodnocení výkonu

${ ./bench.md }

Zdrojový kód pro hodnocení a skripty pro vykreslování grafů najdete v [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench).
