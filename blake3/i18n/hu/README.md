# blake3

BLAKE3 kriptográfiai hash és darabolásos Merkle-alfafák ellenőrzésére szolgáló könyvtár, interfész- és viselkedéskompatibilis a Rust [b3_tree](https://github.com/u220/b3_tree) specifikációval.

Támogat egy alkalmas hash-olást, streamelt inkrementális digest-et, XOF tetszőleges hosszúságú kiterjesztett kimenetet, kulcsos üzenethitelesítést, kontextuson alapuló kulcslevezetést, darabonkénti részhash-visszahívást és streamelt darabolásos összevonást (`Merger`); Native cél esetén ARMv8 NEON és x86_64 AVX-512F+BW / AVX2 futásidejű dispatch C-kiterjesztéseket, Wasm cél esetén SIMD128 párhuzamos tömörítést, Wasm-GC és JS cél esetén nulla-allokációs skaláris regiszteres implementációt használ.

## Használati példák

Importálás a `moon.pkg` fájlba:

```moonbit
import {
  "anydb/api/blake3",
}
```

Szabványos digest, kulcsos hash és darabolásos inkrementális összevonás:

```moonbit
// Standard egyszeri hashelés és szelet-hashelés
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// Kulcsos hitelesítés és kontextuskulcs-leadás
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// Egyszeri kimenetként adja le minden darab részhash-át, megszakítható átvitel és darabolásos ellenőrzéshez
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// Függetlenül kiszámolja az eltolódásnál lévő egyetlen adatdarab részhash-át, majd sorrendben összevonva visszaállítja a gyök-hash-t
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

Streamelt inkrementális hash, darabonkénti részhash-visszahívás és streamelt gyök-összevonás:

```moonbit
// Standard folyamatos írás és kiterjesztett kimenet (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// Streamelt írás, darabhatár-értékű részhash-visszahívás indítása
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// Streamelt összevonóval sorrendben bejegyezve a részhash-akat a gyök-hash visszaállításához
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## Interfészmagyarázat

### Alapösszefoglalás és kulcsos módok

- `empty_hash()`: Üres bemenethez tartozó szabványos BLAKE3 digest visszatérítése
- `hash(data)`: `BytesView` szabványos digest-ének kiszámítása
- `hash_xof(data, out_len)`: meghatározott bájthosszúságú, kiterjeszthető kimenetű összefoglalást generál
- `keyed_hash(key, data)`: Kulccsal történő BLAKE3-MAC kiszámítása
- `derive_key(context, key_material)`: Területelválasztó kontextus string- alapján kulcs levezetése
- `hash_uint64_block(m0, ..., m15, block_len)`: Üzenetregiszterbe betöltött egyetlen darab nulla-allokációs tömörítése; kis-endián sorrendű első 64 bites integer visszatérése

### Darabolásos alfák és párhuzamos összevonás

- `hash_with(data, on_block, block_size?)`: 2 hatványának megfelelő darabolási mérettel végigiterálva minden darab `(offset, block_len, sub_hash)` kimenetét adja, és a gyök-hash-t tér vissza
- `hash_blocks(data, block_size?)`: `(root_hash, block_hashes)` tuple-t ad vissza
- `part_hash(offset, is_only, data, block_size?)`: Függetlenül kiszámolja az `offset`-re igazított pozíció egyetlen darabjának részhash-át (a teljes hossz nem haladja meg egy darab méretét, akkor `is_only = true`)
- `merge_root(hashes)`: Sorrendben rendezett darabonkénti részhash-ak egyszeri összevonásával visszaállítja a gyök digest-ot
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()`, streamelt inkrementális részhash-összevonás

### Folyamatos inkrementális számítás és konstansok

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: Különböző streamelt hasher-ek konstruálása
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: Inkrementális `BytesView` adat hozzáadása, digest kivétele vagy állapot visszaállítása
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: Szabványos hosszú konstansok
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength`, `message()` metódussal

## Teljesítményértékelés

${ ./bench.md }

A benchmark forráskód és rajzolás szkript itt található: [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench).
