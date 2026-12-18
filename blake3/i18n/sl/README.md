# blake3

Knjižnica za kriptografski hash BLAKE3 in preverjanje Merklejevih poddreves po blokih, katere vmesnik in delovanje sta združljiva s specifikacijo Rust [b3_tree](https://github.com/u220/b3_tree).

Podpira enkratno hashranje, inkrementalno izdelavo povzetkov iz pretoka, izhode XOF poljubne dolžine, avtentikacijo sporočil s ključem, izpeljavo ključev iz konteksta, povratne klice za hashe posameznih blokov ter inkrementalno združevanje blokov iz pretoka (`Merger`). Pri ciljni platformi Native omogoča distribucijo C razširitev v času izvajanja z ARMv8 NEON in x86_64 AVX-512F+BW / AVX2; pri ciljni platformi Wasm omogoča vzporedno stiskanje s SIMD128; pri ciljnih platformah Wasm-GC in JS pa izvaja implementacijo z nič dodatne porabe, ki uporablja skalarne registre.

## Primeri uporabe

V `moon.pkg` uvozite:

```moonbit
import {
  "anydb/api/blake3",
}
```

Izračun standardnega povzetka, hasha s ključem in inkrementalnega združevanja po blokih:

```moonbit
// Standardno enkratno hashranje in hashranje rezov
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// Ključna avtentikacija in izpeljava ključa iz konteksta
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// Enkratno izpiši hashe posameznih blokov za nadaljevanje prekinjenega prenosa in preverjanje blokov
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// Samostojno izračunaj hash poddrevesa enega podatkovnega bloka na določenem pomiku, nato pa ga urejeno združi, da obnoviš korenski hash
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

Inkrementalno hashranje iz pretoka, povratni klici za hashe posameznih blokov in inkrementalno združevanje korenskega hasha:

```moonbit
// Standardno pretokovno zapisovanje in razširjeni izhod (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// Pisanje iz pretoka in sprožanje povratnih klicev za hashe posameznih blokov ob mejah blokov
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// Z uporabo združevalnika iz pretoka zaporedoma vnašaj hashe posameznih blokov in obnovi korenski hash
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## Opis vmesnika

### Osnovni povzetki in ključni načini

- `empty_hash()`: vrne standardni povzetek BLAKE3 za prazen vhod
- `hash(data)`: izračuna standardni povzetek za `BytesView`
- `hash_xof(data, out_len)`: generira razširljiv izhodni povzetek z določeno dolžino v bajtih
- `keyed_hash(key, data)`: z uporabo ključa izračuna BLAKE3-MAC
- `derive_key(context, key_material)`: na podlagi kontekstne niza za ločevanje domen izpelje ključ
- `hash_uint64_block(m0, ..., m15, block_len)`: brez dodatne porabe stisne en blok, naložen v registrske spremenljivke sporočila, in vrne prvih 64 bitov celih števil v little-endian vrstnem redu

### Poddrevesa po blokih in vzporedno združevanje

- `hash_with(data, on_block, block_size?)`: prehodno obdeluje vhod po blokih z velikostjo, ki je potenca števila 2, za vsak blok izpiše `(offset, block_len, sub_hash)` in vrne korenski hash
- `hash_blocks(data, block_size?)`: vrne tuple `(root_hash, block_hashes)`
- `part_hash(offset, is_only, data, block_size?)`: samostojno izračuna hash poddrevesa enega bloka podatkov, poravnanega na položaj `offset` (če skupna dolžina ne presega velikosti enega bloka, nastavi `is_only = true`)
- `merge_root(hashes)`: z enkratnim združevanjem urejenih hashev posameznih blokov obnovi korenski povzetek
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()` – inkrementalno združuje hashe posameznih blokov iz pretoka

### Pretokovno inkrementalno izračunavanje in konstante

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: ustvari različne tipe hasherjev za pretok
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: inkrementalno dodaja podatke tipa `BytesView`, izvleče povzetek ali ponastavi stanje
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: konstante standardnih dolžin
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength`; zagotavlja metodo `message()`

## Ocenjevanje zmogljivosti

${ ./bench.md }

Vzorčna koda za merjenje in skripte za risanje so na voljo v [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench).
