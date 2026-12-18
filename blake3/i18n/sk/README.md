# blake3

Kryptografická hashovacia knižnica BLAKE3 a knižnica na overovanie Merkleových podstromov po blokoch, ktorej rozhranie a správanie sú kompatibilné so špecifikáciou Rust [b3_tree](https://github.com/u220/b3_tree).

Podporuje jednorazové hashovanie, priebežné inkrementálne výpočty súhrnu, XOF s výstupom ľubovoľnej dĺžky, overovanie správ pomocou kľúča, odvodzovanie kľúčov z kontextu, volania spätnej väzby pre podhashy jednotlivých blokov a priebežné slučovanie blokov (`Merger`). Pri natívnych cieľoch aktivuje distribúciu rozšírení v C využívajúcich ARMv8 NEON a x86_64 AVX-512F+BW / AVX2 v čase spustenia; pri cieľoch Wasm aktivuje paralelné kompresie SIMD128 a pri cieľoch Wasm-GC a JS používa implementáciu bez alokácie založenú na skalárnych registroch.

## Príklady použitia

Importujte v `moon.pkg`:

```moonbit
import {
  "anydb/api/blake3",
}
```

Výpočet štandardného súhrnu, kľúčového hashu a priebežného slučovania podľa blokov:

```moonbit
// Štandardné jednorazové hašovanie a hašovanie výseku
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// Overovanie kľúčom a odvodzovanie kľúča z kontextu
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// Jednorazovo výstupuje podhash každého bloku, čo umožňuje pokračovať od bodu prerušenia a overovať bloky
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// Nezávisle vypočíta podhash jedného bloku na danom posune a následne ich v správnom poradí slučuje, aby obnovil koreňový hash
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

Priebežné inkrementálne hashovanie, volanie spätnej väzby pre podhashy jednotlivých blokov a priebežné slučovanie koreňa:

```moonbit
// Štandardný priebežný zápis a rozšíriteľný výstup (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// Priebežne zapisuje dáta a pri hraniciach blokov spúšťa volanie spätnej väzby pre podhashy
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// Pomocou priebežného slučovača postupne pridáva podhashy v správnom poradí a obnovuje koreňový hash
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## Popis rozhrania

### Základný súhrn a režimy s kľúčom

- `empty_hash()`: Vráti štandardný súhrn BLAKE3 pre prázdny vstup.
- `hash(data)`: Vypočíta štandardný súhrn pre `BytesView`.
- `hash_xof(data, out_len)`: Vygeneruje rozšíriteľný výstupný súhrn so zadanou dĺžkou v bajtoch
- `keyed_hash(key, data)`: Pomocou kľúča vypočíta BLAKE3-MAC.
- `derive_key(context, key_material)`: Odvodí kľúč na základe reťazca kontextu s oddelením domény.
- `hash_uint64_block(m0, ..., m15, block_len)`: Vykoná kompresiu jedného bloku vloženého do registrov správy bez alokácie a vráti prvých 64 bitov v poradí little-endian.

### Blokové podstromy a paralelné slučovanie

- `hash_with(data, on_block, block_size?)`: Prechádza dáta podľa veľkosti bloku, ktorá je mocninou dvojky, pre každý blok vypisuje `(offset, block_len, sub_hash)` a vracia koreňový hash.
- `hash_blocks(data, block_size?)`: Vráti dvojicu `(root_hash, block_hashes)`.
- `part_hash(offset, is_only, data, block_size?)`: Nezávisle vypočíta podhash jedného bloku dát zarovnaného na pozíciu `offset` (ak celková dĺžka nepresahuje veľkosť jedného bloku, nastavte `is_only = true`).
- `merge_root(hashes)`: Jednorazovo slúči usporiadané podhashy jednotlivých blokov a obnoví koreňový súhrn.
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()` – priebežne a inkrementálne slučuje podhashy.

### Priebežné inkrementálne výpočty a konštanty

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: Konštruuje rôzne typy priebežných hashovacích objektov.
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: Inkrementálne pridáva dáta typu `BytesView`, extrahuje súhrn alebo resetuje stav.
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: Konštanty štandardných dĺžok.
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength` – poskytuje metódu `message()`.

## Hodnotenie výkonu

${ ./bench.md }

Výkonnostný zdrojový kód a skripty na generovanie grafov nájdete v [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench).
