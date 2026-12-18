# blake3

BLAKE3 krüptograafiline hašimis- ja plokkide kaupa Merkle' alampuude kontrollimise teek; liides ja käitumine on ühilduvad Rusti [b3_tree](https://github.com/u220/b3_tree) spetsifikatsiooniga.

Toetab ühekordset hašimist, voogude järkjärgulist kokkuvõtet, XOF-i suvalise pikkusega laiendatud väljundit, võtmega sõnumiautentimist, kontekstipõhist võtmejuurimist, iga ploki alahaši tagasisidet ning voogude plokkide ühendamist (`Merger`). Native-eesmärkide puhul on käivitatud ARMv8 NEON ja x86_64 AVX-512F+BW / AVX2 ajastusajal C-laiendused; Wasm-eesmärkide puhul on käivitatud SIMD128 paralleelne tihendamine; Wasm-GC- ja JS-eesmärkide puhul rakendatakse null-eraldiseerimisega skalaarregistreid kasutavat rakendust.

## Kasutusnäited

Impordi failis `moon.pkg`:

```moonbit
import {
  "anydb/api/blake3",
}
```

Standardse kokkuvõtte, võtmehaši ja plokkide kaupa järkjärgulise ühendamise arvutamine:

```moonbit
// Standardne ühekordne räsi ja lõigu räsi
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// Võtmega autentimine ja kontekstipõhine võtme tuletamine
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// Väljundab ühekordse käiguga iga ploki alahaši, et võimaldada katkestuskohast jätkamist ja plokkide kontrollimist
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// Arvuta eraldi nihke kohas asuva üksiku andmeploki alahaši ning ühenda seejärel järjekorras, et taastada juurhaš
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

Voogude järkjärguline hašimine, iga ploki alahaši tagasiside ja voogude juure ühendamine:

```moonbit
// Standardne voogedastatav kirjutamine ja laiendatud väljund (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// Kirjuta voogu ja käivita plokkide piiridel alahaši tagasiside
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// Kasuta voogude ühendajat, et sisestada alahašid järjekorras ja taastada juurhaš
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## Liidese kirjeldus

### Põhikokkuvõte ja võtmerežiimid

- `empty_hash()`: tagastab tühise sisendi vastava standardse BLAKE3 kokkuvõtte
- `hash(data)`: arvutab `BytesView`-i standardse kokkuvõtte
- `hash_xof(data, out_len)`: genereerib määratud baitpikkusega laiendatava väljundi kokkuvõtte
- `keyed_hash(key, data)`: arvutab võtmega BLAKE3-MAC-i
- `derive_key(context, key_material)`: juurib võtme domeeni eraldava kontekstistruungi põhjal
- `hash_uint64_block(m0, ..., m15, block_len)`: teostab sõnumiregistritesse pakitud üksiku ploki null-eraldiseerimisega tihendamise ja tagastab väikeseotsa järjestuses esimesed 64 biti täisarvuna

### Plokkide alampuud ja paralleelne ühendamine

- `hash_with(data, on_block, block_size?)`: läbib andmed 2 astme suurusega plokkide kaupa, väljundab iga ploki `(offset, block_len, sub_hash)` ja tagastab juurhaši
- `hash_blocks(data, block_size?)`: tagastab `(root_hash, block_hashes)` tupli
- `part_hash(offset, is_only, data, block_size?)`: arvutab eraldi `offset`-iga joondatud asukoha üksiku andmeploki alahaši (kui kogupikkus ei ületa ploki suurust, sea `is_only = true`)
- `merge_root(hashes)`: ühendab korraga järjestatud iga ploki alahašid ja taastab juurkokkuvõtte
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()` — alahašide voogude järkjärguline ühendamine

### Voogedastatav inkrementaalne arvutus ja konstandid

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: erinevate voogude hašijate loomine
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: lisab järkjärgult `BytesView`-i andmeid, tuletab kokkuvõtte või lähtestab oleku
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: standardpikkuste konstandid
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength`, pakub meetodit `message()`

## Jõudluse hindamine

${ ./bench.md }

Hindamiskoodi ja joonistamisskriptide asukoht: [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench).
