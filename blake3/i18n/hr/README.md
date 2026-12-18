# blake3

BLAKE3 kriptografska hash i provjera podstabala Merklea po blokovima, sučeljem i ponašanjem kompatibilna sa specifikacijom Rust [b3_tree](https://github.com/u220/b3_tree).

Podržava jednokratno haširanje, inkrementalno izračunavanje sažetka u struji, XOF izlaz proizvoljne duljine, autentičnost poruke s ključem, izvođenje ključa iz konteksta, povratne pozive za sub-hash po bloku te inkrementalno spajanje blokova u struji (`Merger`). Za nativne ciljeve omogućuje distribuciju C proširenja uz upotrebu ARMv8 NEON-a i x86_64 AVX-512F+BW / AVX2 tijekom izvršavanja; za Wasm ciljeve omogućuje paralelno komprimiranje uz SIMD128; za Wasm-GC i JS ciljeve izvršava implementaciju bez dodjela memorije, koristeći skalarni registar.

## Primjeri uporabe

Uvesti u `moon.pkg`:

```moonbit
import {
  "anydb/api/blake3",
}
```

Izračunavanje standardnog sažetka, haša s ključem i inkrementalnog spajanja po blokovima:

```moonbit
// Jednokratno hasiranje i hasiranje presjeka
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// Autentikacija s ključem i izvođenje ključa iz konteksta
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// Jednokratno ispisivanje sub-hash po bloku, za nastavak pri prekidima i provjeru blokova
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// Neovisno izračunavanje sub-hash pojedinačnog bloka podataka na zadanom pomaku, a zatim uređeno spajanje radi obnavljanja korijenskog haša
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

Inkrementalno haširanje u struji, povratni pozivi za sub-hash po bloku i inkrementalno spajanje korijena u struji:

```moonbit
// Standardno pisanje u struji i prošireni izlaz (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// Pisanje u struji i pokretanje povratnih poziva za sub-hash na granicama blokova
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// Upotreba spajalice za struje za redovito ubacivanje sub-hash radi obnavljanja korijenskog haša
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## Opis sučelja

### Osnovni sažeci i načini rada s ključem

- `empty_hash()`: vraća standardni BLAKE3 sažetak za prazan ulaz
- `hash(data)`: izračunava standardni sažetak za `BytesView`
- `hash_xof(data, out_len)`: generira sažetak proširenog izlaza zadane duljine u bajtovima
- `keyed_hash(key, data)`: izračunava BLAKE3-MAC uz uporabu ključa
- `derive_key(context, key_material)`: izvodi ključ na temelju kontekstualnog niza za odvajanje domene
- `hash_uint64_block(m0, ..., m15, block_len)`: izvodi komprimiranje bez dodjela memorije na jednom bloku učitanom u registre poruke i vraća prvih 64 bita kao cijeli broj u little-endian formatu

### Podstabla po blokovima i paralelno spajanje

- `hash_with(data, on_block, block_size?)`: prolazi kroz blokove veličine koja je potencija broja 2, za svaki blok ispisuje `(offset, block_len, sub_hash)` i vraća korijenski haš
- `hash_blocks(data, block_size?)`: vraća tuplu `(root_hash, block_hashes)`
- `part_hash(offset, is_only, data, block_size?)`: neovisno izračunava sub-hash podataka u jednom bloku poravnanom na `offset` (ako ukupna duljina ne prelazi duljinu bloka, postavite `is_only = true`)
- `merge_root(hashes)`: jednokratno spaja uređene sub-hash po bloku i obnavlja korijenski sažetak
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()`; inkrementalno spaja sub-hash u struji

### Inkrementalno izračunavanje u struji i konstante

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: konstruira različite tipove hašera za rad u struji
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: inkrementalno dodaje podatke tipa `BytesView`, izvlači sažetak ili resetira stanje
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: konstante standardnih duljina
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength`; pruža metodu `message()`

## Procjena performansi

${ ./bench.md }

Izvorni kod za benchmarke i skripte za crtanje nalaze se u [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench).
