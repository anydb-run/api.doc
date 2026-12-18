# blake3

BLAKE3-kryptografinen hajautus- ja lohkoittaisen Merkle-alipuun tarkistuskirjasto, jonka rajapinnat ja käyttäytyminen ovat yhteensopivia Rustin [b3_tree](https://github.com/u220/b3_tree) -määrittelyn kanssa.

Tukee kertaluonteista hajautusta, suoratoistoista inkrementaalista tiivistettä, XOF-muotoista mielivaltaisen pituuden laajennettua tuottoa, avainpohjaista viestin todennusta, kontekstista avaimenjohtamista, kunkin lohkon alihajautuskutsuja sekä suoratoistoista lohkojen yhdistämistä (`Merger`). Natiivikohteissa aktivoituvat ARMv8 NEON ja x86_64 AVX-512F+BW- / AVX2-ajonaikaissajaotetut C-laajennukset, Wasm-kohteissa aktivoituu SIMD128-rinnakkaispuristus, ja Wasm-GC- sekä JS-kohteissa ajetaan nolla-muistivarausten skalaarirekisteritoteutus.

## Käyttöesimerkkejä

Tuonti `moon.pkg`-tiedostoon:

```moonbit
import {
  "anydb/api/blake3",
}
```

Vakiotiivisteen, avainhajautteen ja lohkoittaisen inkrementaalisen yhdistämisen laskeminen:

```moonbit
// Vakio kertaluonteinen hajautus ja viiluhajautus
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// Avaintodennus ja kontekstista avaimenjohtaminen
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// Kunkin lohkon alihajautuksen kertaluonteinen tuotto jatkuvan siirron palauttamista ja lohkoittaisen tarkistuksen varten
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// Yksittäisen datalohkon alihajautuksen erillinen laskeminen siirtymäkohdassa, minkä jälkeen juurihajautteen palauttaminen järjestetyllä yhdistämisellä
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

Suoratoistoinen inkrementaalinen hajautus, kunkin lohkon alihajautuskutsu ja suoratoistoinen juuren yhdistäminen:

```moonbit
// Vakio suoratoistokirjoitus ja laajennettu tuotto (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// Suoratoistokirjoitus ja alihajautuskutsun käynnistäminen lohkorajoilla
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// Suoratoistoisen yhdistäjän käyttö alihajautteiden syöttämiseen järjestyksessä juurihajautteen palauttamiseksi
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## Rajapintaselostus

### Perustiivisteet ja avainmode

- `empty_hash()`: Palauttaa tyhjälle syötteelle vastaavan vakio-BLAKE3-tiivisteen
- `hash(data)`: Laskee `BytesView`-tietueen vakiotiivisteen
- `hash_xof(data, out_len)`: Tuottaa määritellyn tavupituuden laajennettavissa olevan tiivisteen
- `keyed_hash(key, data)`: Laskee BLAKE3-MACin avainta käyttäen
- `derive_key(context, key_material)`: Johtaa avaimen domain-eroton merkkijono kontekstina
- `hash_uint64_block(m0, ..., m15, block_len)`: Suorittaa nolla-muistivarausten puristuksen viestirekistereihin ladatulle yksittäiselle lohkolle ja palauttaa 64 alinta bittiä pienellä päätteellä

### Lohkoittaiset alipuiden ja rinnakkainen yhdistäminen

- `hash_with(data, on_block, block_size?)`: Käy läpi lohkojen `(offset, block_len, sub_hash)`-tietueet 2:n potenssina määritellyllä lohkokoolla ja palauttaa juurihajautteen
- `hash_blocks(data, block_size?)`: Palauttaa `(root_hash, block_hashes)`-tupelin
- `part_hash(offset, is_only, data, block_size?)`: Laskee erikseen `offset`-kohdassa kohdistuvan yksittäisen datalohkon alihajautteen (aseta `is_only = true`, jos kokonaispituus ei ylitä yhden lohkon pituutta)
- `merge_root(hashes)`: Yhdistää järjestyksessä annetut kunkin lohkon alihajautteet yhdellä kertaa juurihajautteen palauttamiseksi
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()` – suoratoistoinen alihajautteiden inkrementaalinen yhdistäminen

### Suoratoistoinen inkrementaalinen laskenta ja vakiot

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: Luo erilaisia suoratoistoisia hajauttimia
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: Lisää inkrementaalisesti `BytesView`-tietoa, poimii tiivisteen tai nollaa tilan
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: Vakiopituudet
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength` – tarjoaa `message()`-metodin

## Suorituskykyarvioinnit

${ ./bench.md }

Arvioinnin lähdekoodi ja piirrosskriptit löytyvät osoitteesta [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench).
