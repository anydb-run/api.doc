# blake3

BLAKE3 – knihovna pro kryptografické hašování a ověřování Merkleových podstromů pomocí bloků, jejíž rozhraní a chování jsou kompatibilní se specifikací Rust [b3_tree](https://github.com/u220/b3_tree).

Podporuje jednorázové hašování, přírůstkové souhrny ze streamu, libovolně dlouhé rozšířené výstupy XOF, ověřování zpráv s klíčem, odvozování klíčů z kontextu, zpětná volání pro podhaše jednotlivých bloků a streamové slučování bloků (`Merger`). Pro nativní cíle aktivuje C rozšíření s ARMv8 NEON a x86_64 AVX-512F+BW / AVX2 a jejich rozdělováním v době běhu; pro cíle Wasm zapíná paralelní kompresi SIMD128 a pro cíle Wasm-GC a JS používá implementaci bez alokace pracující se skalárními registry.

## Příklady použití

Importujte do `moon.pkg`:

```moonbit
import {
  "anydb/api/blake3",
}
```

Výpočet standardního souhrnu, haše s klíčem a přírůstkového slučování po blocích:

```moonbit
// Standardní jednorázové hašování a hašování řezů
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// Ověřování s klíčem a odvozování klíčů z kontextu
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// Jednorázově vrací podhaš každého bloku, což umožňuje navázat přerušený přenos a ověřovat bloky
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// Nezávisle vypočítá podhaš jednoho datového bloku na zadaném posunu a poté jej seřazeně sloučí, aby se obnovil kořenový haš
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

Přírůstkové hašování ze streamu, zpětná volání pro podhaše jednotlivých bloků a streamové slučování do kořenového haše:

```moonbit
// Standardní zápis do streamu a rozšířený výstup (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// Streamově zapisujte data a na hranicích bloků spouštějte zpětná volání pro podhaše
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// Pomocí streamového slučovače postupně vkládejte podhaše a obnovte kořenový haš
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## Popis rozhraní

### Základní souhrny a režimy s klíčem

- `empty_hash()`: vrátí standardní souhrn BLAKE3 pro prázdný vstup
- `hash(data)`: vypočítá standardní souhrn pro `BytesView`
- `hash_xof(data, out_len)`: vygeneruje rozšířený výstup o zadaném počtu bajtů
- `keyed_hash(key, data)`: pomocí klíče vypočítá BLAKE3-MAC
- `derive_key(context, key_material)`: odvodí klíč na základě řetězce kontextu pro oddělení domén
- `hash_uint64_block(m0, ..., m15, block_len)`: provede kompresi jednoho bloku uloženého v registrach zprávy bez alokace a vrátí prvních 64 bitů v pořadí little-endian

### Blokové podstromy a paralelní slučování

- `hash_with(data, on_block, block_size?)`: prochází data podle velikosti bloku (mocnina dvojky), pro každý blok vrací `(offset, block_len, sub_hash)` a nakonec vrátí kořenový haš
- `hash_blocks(data, block_size?)`: vrátí dvojici `(root_hash, block_hashes)`
- `part_hash(offset, is_only, data, block_size?)`: nezávisle vypočítá podhaš jednoho bloku dat zarovnaného na pozici `offset` (pokud celková délka nepřesahuje velikost jednoho bloku, nastavte `is_only = true`)
- `merge_root(hashes)`: jednorázově sloučí seřazené podhaše jednotlivých bloků a obnoví kořenový souhrn
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()` – přírůstkové slučování podhašů ze streamu

### Inkrementální výpočet ze streamu a konstanty

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: vytvářejí různé typy streamových hašovačů
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: přírůstkově přidávají data typu `BytesView`, extrahují souhrn nebo resetují stav
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: konstanty pro standardní délky
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength` – poskytují metodu `message()`

## Hodnocení výkonu

${ ./bench.md }

Zdrojový kód pro benchmarky a skripty pro vykreslování grafů najdete v [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench).
