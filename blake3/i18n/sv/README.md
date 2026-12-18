# blake3

BLAKE3-bibliotek för kryptografisk hashning och validering av blockindelade Merkle-underträd, med gränssnitt och beteende kompatibelt med Rust-specifikationen [b3_tree](https://github.com/u220/b3_tree).

Stödjer engångshashning, strömbaserad inkrementell sammanfattning, XOF-utdata med godtycklig längd, nyckelbaserad meddelandeautentisering, nyckelhärledning med kontext, anropsfunktioner för blockdelhashar samt strömbaserad blockssammanslagning (`Merger`). För Native-mål aktiveras C-tillägg med distribuerad körning för ARMv8 NEON och x86_64 AVX-512F+BW / AVX2. För Wasm-mål aktiveras parallell komprimering med SIMD128, och för Wasm-GC- och JS-mål körs en skalär registerimplementation utan allokeringar.

## Användningsexempel

Importera i `moon.pkg`:

```moonbit
import {
  "anydb/api/blake3",
}
```

Beräkna standardiserade sammanfattningar, nyckelhashar och inkrementell sammanslagning per block:

```moonbit
// Standardmässig engångshashning och hashning av slices
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// Nyckelbaserad autentisering och härledning av nycklar från kontext
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// Skriv ut delhashen för varje block i ett svep, för återupptagning från avbrott och blockvalidering
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// Beräkna delhashen för ett enskilt datablock vid en given offset separat, och slå sedan samman dem i ordning för att återställa rothashen
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

Strömbaserad inkrementell hashning, anropsfunktioner för blockdelhashar samt strömbaserad sammanslagning till rothash:

```moonbit
// Standardmässig ström-skrivning och utökad utdata (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// Skriv data som en ström och trigga anropsfunktioner för delhashar vid blockgränser
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// Använd en strömbaserad sammanslagare för att successivt mata in delhashar i ordning och återställa rothashen
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## Gränssnittsbeskrivning

### Grundläggande sammanfattning och nyckellägen

- `empty_hash()`: returnerar standard-BLAKE3-sammanfattningen för tom indata
- `hash(data)`: beräknar standard-sammanfattningen för en `BytesView`
- `hash_xof(data, out_len)`: Genererar en utökbar utdatamässig sammanfattning med angiven längd i byte.
- `keyed_hash(key, data)`: beräknar BLAKE3-MAC med en nyckel
- `derive_key(context, key_material)`: härleder en nyckel utifrån en domänseparerande kontextsträng
- `hash_uint64_block(m0, ..., m15, block_len)`: utför en allokeringfri komprimering av ett enda block som laddats i meddelanderegistren och returnerar de första 64 bitarna som heltal i little-endian-ordning

### Blockindelade träd och parallell sammanslagning

- `hash_with(data, on_block, block_size?)`: itererar över data med en blockstorlek som är en potens av två, anropar `on_block` för varje block med `(offset, block_len, sub_hash)` och returnerar rothashen
- `hash_blocks(data, block_size?)`: returnerar en tupel `(root_hash, block_hashes)`
- `part_hash(offset, is_only, data, block_size?)`: beräknar oberoende delhashen för ett enskilt datablock justerat efter `offset` (sätt `is_only = true` om den totala längden inte överstiger ett block)
- `merge_root(hashes)`: slår på en gång samman en ordnad lista med delhashar för att återställa rotsammanfattningen
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()` – för strömbaserad inkrementell sammanslagning av delhashar

### Ströminkrementell beräkning och konstanter

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: konstruerar olika typer av strömbaserade hashare
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: lägger successivt till `BytesView`-data, extraherar en sammanfattning eller återställer tillståndet
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: konstanter för standardlängder
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength` – med metoden `message()`

## Prestandautvärdering

${ ./bench.md }

Källkod för utvärdering och skript för diagram finns i [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench).
