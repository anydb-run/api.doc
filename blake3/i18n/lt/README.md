# blake3

BLAKE3 kriptografinio maišavimo ir blokuoto Merkle po-medžių patikros biblioteka, sąsajos ir elgsenos atžvilgiu suderinama su Rust [b3_tree](https://github.com/u220/b3_tree) specifikacija.

Palaiko vienkartinį maišavimą, srautinį inkrementinį suvestinį, XOF bet kokio ilgio išplėstinį išvestį, raktinį pranešimo autentifikavimą, kontekstinį rakto generavimą, kiekvieno bloko submaišos skambučius ir srautinį blokų sujungimą (`Merger`). Native tikslinėse platformose įgalina ARMv8 NEON bei x86_64 AVX-512F+BW / AVX2 paleidimo metu paskirstomus C papildinius, Wasm tikslinėse platformose įgalina SIMD128 lygiagretųjį suspaudimą, o Wasm-GC ir JS tikslinėse platformose veikia be priskyrimo naudojant skaliarinį registrų įgyvendinimą.

## Naudojimo pavyzdžiai

Įtraukti „moon.pkg“:

```moonbit
import {
  "anydb/api/blake3",
}
```

Apskaičiuokite standartinį suvestinį, raktinę maišą ir inkrementinį blokų sujungimą:

```moonbit
// Standartinis vienkartinis maišavimas ir skilties maišavimas
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// Raktinė autentifikacija ir kontekstinio rakto generavimas
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// Vienkartinai išveskite kiekvieno bloko submaišą, skirtą pertraukos vietos atkūrimui ir blokų patikrai
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// Nepriklausomai apskaičiuokite atitinkamos poslinkio vietos vieno duomenų bloko submaišą, tada tvarkingai sujunkite ir atkurkite šaknies maišą
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

Srautinis inkrementinis maišavimas, kiekvieno bloko submaišos skambučiai ir srautinis šaknies sujungimas:

```moonbit
// Standartinis srautinis įrašymas ir išplėstinė išvestis (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// Srautiškai įrašykite ir pasiekus bloko ribą suaktyvinkite submaišos skambutį
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// Naudodami srautinį jungiklį tvarkingai įterpkite submaišas ir atkurkite šaknies maišą
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## Sąsajos aprašymas

### Pagrindinė maišos suma ir raktinis režimas

- `empty_hash()`: grąžina tuščios įvesties atitinkamą standartinį BLAKE3 suvestinį
- `hash(data)`: apskaičiuoja `BytesView` standartinį suvestinį
- `hash_xof(data, out_len)`: sugeneruoja išplėstinės išvesties maišos sumą nurodytu baitų ilgiu
- `keyed_hash(key, data)`: naudojant raktą apskaičiuoja BLAKE3-MAC
- `derive_key(context, key_material)`: remiantis domeno atskyrimo konteksto eilute generuoja raktą
- `hash_uint64_block(m0, ..., m15, block_len)`: be priskyrimo suspaudžia vieno bloko duomenis, įkeltus į pranešimo registrus, ir grąžina pirmuosius 64 bitus mažojo endijano tvarka

### Blokų po-medžiai ir lygiagretusis sujungimas

- `hash_with(data, on_block, block_size?)`: blokų dydžiu, esančiu 2 sveikąjį laipsnį, eina per duomenis, išveda kiekvieno bloko `(offset, block_len, sub_hash)` ir grąžina šaknies maišą
- `hash_blocks(data, block_size?)`: grąžina `(root_hash, block_hashes)` tuple
- `part_hash(offset, is_only, data, block_size?)`: nepriklausomai apskaičiuoja `offset` išlygintoje vietoje esančio vieno bloko duomenų submaišą (jei bendras ilgis neviršija vieno bloko, nustatykite `is_only = true`)
- `merge_root(hashes)`: vienu kartu sujungia tvarkingai išdėstytas kiekvieno bloko submaišas ir atkuria šaknies suvestinį
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()` – srautinis inkrementinis submaišų sujungimas

### Srautinis inkrementinis skaičiavimas ir konstantos

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: sukuria įvairių tipų srautinius maišiklius
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: inkrementiškai prideda `BytesView` duomenis, išgauna suvestinį arba nulinuoja būseną
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: standartinės ilgio konstantos
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength`, pateikia `message()` metodą

## Našumo vertinimas

${ ./bench.md }

Vertinimo šaltinio kodas ir grafikonų brėžimo scenarijai pateikiami [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench).
