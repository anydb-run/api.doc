# ihash

Magas sebességű hash-, XOF- és ugrálható kulcsfolyam-könyvtár AES-körfüggvényeken és többrétegű SIMD-fa-összevonáson alapulva; viselkedésében kompatibilis a Rust [ihash](https://github.com/u220/ihash) protokolljával, minden háttérrendszeri célplatformon azonos bitkimenetet biztosítva.

A natív célplatformok az ARMv8 Crypto AES-t és az x86_64 AVX-512 VAES / AES-NI-t használják (futásidőbeli dispatching, skáláris visszaesés a hardverutasítások nélküli processzorok számára); a Wasm-célplatformok SIMD128 VPERM AES-t alkalmaznak, a Wasm-GC- és JS-célplatformok pedig nullamemória-allokációt igénylő T-Table AES-t futtatanak. Többféle szélességű összefoglalót, `Hasher` típusú inkrementális hashelést és a `seek` / `fork` műveleteket támogató `Stream` kulcsfolyam-olvasót kínál.

## Használati példa

Importálás a `moon.pkg` fájlban:

```moonbit
import {
  "anydb/api/ihash",
}
```

Többféle bitméretű összefoglalás kiszámítása, inkrementális írás és determinisztikus kulcsfolyam származtatása:

```moonbit
// 64 bites és 256 bites összefoglalás egyidejű kiszámítása
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// Inkrementális, folyamatos írás többféle skálárérték és bájtszelet bevitelével
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// Véletlenszerűen pozicionálható (seek) és elágaztatható (fork) kulcsfolyam létrehozása
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## Felületi leírás

### Összefoglalás-kiszámítás

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: nullamásolásos `BytesView`-t fogad, opcionálisan megadható `seed` mellett különböző szélességű kisvégű összefoglalást számít
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: nullamásolásos összefoglalás-kiszámító felület `FixedArray[Byte]` típusú adatokhoz

### Inkrementális írás és folyamatos kulcsfolyam

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## Teljesítményértékelés

${ ./bench.md }

Az értékelés forráskódja és a grafikonokat készítő szkript az [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench) elérhetőségen található.
