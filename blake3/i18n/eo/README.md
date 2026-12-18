# blake3

BLAKE3 kriptologia hakaĵa kaj fragmenta Merkle-subarba kontrolbiblioteko, kies interfaco kaj konduto kongruas kun la Rusta [b3_tree](https://github.com/u220/b3_tree)-specifo.

Subtenas unufojan hakaĵadon, fluigan inkrementan resumon, XOF-elon de ajna longo, ŝlosilan mesaĝan aŭtentikon, kuntekstan ŝlosilan elprenadon, subhakaĵajn revokojn por ĉiu fragmento kaj fluigan fragmentan kunfandon (`Merger`); por la Native-celo aktivigas ARMv8 NEON kaj x86_64 AVX-512F+BW / AVX2 kun funkciotempa dissendo de C-krustoj, por la Wasm-celo aktivigas SIMD128-paralelan kunpremadon, kaj por la Wasm-GC- kaj JS-celoj funkcigas senalokaĵan skalaran registran implementon.

## Ekzemploj de uzo

Enkonduku en `moon.pkg`:

```moonbit
import {
  "anydb/api/blake3",
}
```

Kalkulu normajn resumojn, ŝlosilajn hakaĵojn kaj fragmentajn inkrementajn kunfandojn:

```moonbit
// Norma unufoja haŝado kaj haŝado de tranĉaĵoj
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// Ŝlosila aŭtentigo kaj derivado de ŝlosiloj el kunteksto
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// Unufoje eligu la subhakaĵon de ĉiu fragmento por repreno post interrompo kaj fragmenta kontrolado
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// Sendepende kalkulu la subhakaĵon de unu datuma fragmento ĉe la ofseto, poste kunfandu ili ordigite por restarigi la radikan hakaĵon
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

Fluiga inkrementa hakaĵado, subhakaĵaj revokoj por ĉiu fragmento kaj fluiga radik-kunfando:

```moonbit
// Norma fluiga skribado kaj etendebla eldiro (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// Fluige skribu kaj aktivigu subhakaĵan revokon ĉe fragmentlimoj
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// Uzante la fluigan kunfandilon, enigu subhakaĵojn sekve por restarigi la radikan hakaĵon
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## Interfaca priskribo

### Bazaj resumaj kaj ŝlosilaj reĝimoj

- `empty_hash()`: returnas la norman BLAKE3-resumon por nula enigo
- `hash(data)`: kalkulas la norman resumon de `BytesView`
- `hash_xof(data, out_len)`: Generas etendeble elireman resumon de la specifita bajta longo
- `keyed_hash(key, data)`: uzas ŝlosilon por kalkuli BLAKE3-MAC
- `derive_key(context, key_material)`: elprenas ŝlosilon el domajndisiga kunteksta ĉeno
- `hash_uint64_block(m0, ..., m15, block_len)`: senalokaĵe kunpremas unu fragmenton enmetitan en mesaĝajn registrojn kaj returnas la unuajn 64 bitojn en little-endian-ordo

### Fragmentaj subarboj kaj paralela kunfando

- `hash_with(data, on_block, block_size?)`: trairas laŭ fragmentgrando, kiu estas potenco de 2, eligas por ĉiu fragmento `(offset, block_len, sub_hash)` kaj returnas la radikan hakaĵon
- `hash_blocks(data, block_size?)`: returnas la tuplon `(root_hash, block_hashes)`
- `part_hash(offset, is_only, data, block_size?)`: sendepende kalkulas la subhakaĵon de unu fragmento alineita ĉe `offset` (se la totala longo ne superas la fragmentlongon, metu `is_only = true`)
- `merge_root(hashes)`: unufoje kunfandas la ordigitajn subhakaĵojn de ĉiuj fragmentoj por restarigi la radikan resumon
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()` — fluige kaj inkremente kunfandas subhakaĵojn

### Fluaj inkrementaj kalkuloj kaj konstantoj

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: konstruas diversajn fluigajn hakaĵilojn
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: paŝe aldoni datumojn de `BytesView`, eltiri la resumon aŭ restarigi la staton
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: normaj longokonstantoj
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength`, provizas la metodon `message()`

## Rendimentaj testoj

${ ./bench.md }

Vidu la fontkodon por benvilado kaj la skriptojn por desegnado en [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench).
