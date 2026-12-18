# blake3

BLAKE3 kriptografia-hashing eta bloke-zuhaitzen Merkle azpi-zuhaitzen egiaztapenerako liburutegia; interfazeak eta portaera Rust-eko [b3_tree](https://github.com/u220/b3_tree) espezifikazioarekin bateragarriak.

Onartzen ditu behin baino behetako hashing, fluxu bidezko laburpen handigarriak, XOF edozein luzerako irteera-luzapenak, giltzazko mezu-autentifikazioa, testuinguru-giltzen deribazioa, bloke bakoitzeko azpi-hash deialdiak eta fluxu bidezko bloke-batuketa (`Merger`). Native helburuetan ARMv8 NEON eta x86_64 AVX-512F+BW / AVX2 denboran banatutako C hedapenak aktibatzen ditu; Wasm helburuetan SIMD128 bidezko konpresio paraleloa aktibatzen du; Wasm-GC eta JS helburuetan zero-esleipeneko erregistro eskalarren inplementazioa exekutatzen du.

## Erabilera-adibideak

`moon.pkg` fitxategian inportatu:

```moonbit
import {
  "anydb/api/blake3",
}
```

Laburpen estandarrak, giltza-hashak eta bloke bakoitzaren arabera handitutako batuketak kalkulatzea:

```moonbit
// Haxi bakarreko kalkulua eta slice-haxia
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// Giltza-autentifikazioa eta testuinguru-giltzen deribazioa
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// Behin baino behetako irteera bloke bakoitzeko azpi-hashea, etenaldietan jarraitzeko eta blokeak egiaztatzeko
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// Desplazamenduan dagoen datu-bloke bakar baten azpi-hashea independentean kalkulatzea, eta ondoren ordenan batuz erro-hashea berrezartzea
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

Fluxu bidezko hashing handigarria, bloke bakoitzeko azpi-hash deialdia eta fluxu bidezko erro-batuketa:

```moonbit
// Idazketa fluxu estandarra eta irteera-luzapena (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// Fluxu bidez idaztea eta bloke-mugetan azpi-hash deialdia aktibatzea
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// Fluxu-batugailua erabiliz azpi-hashak ordenan txertatzea erro-hashea berrezartzeko
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## Interfazearen deskribapena

### Laburpen oinarriak eta giltza-moduak

- `empty_hash()`: sarrera hutsari dagokion BLAKE3 laburpen estandarra itzultzen du
- `hash(data)`: `BytesView` baten laburpen estandarra kalkulatzen du
- `hash_xof(data, out_len)`: byte-kopuru zehaztuko irteera-luzagarriko laburpena sortzen du
- `keyed_hash(key, data)`: BLAKE3-MAC kalkulatzen du giltza baten bidez
- `derive_key(context, key_material)`: domain-separation testuinguru-kate baten oinarrituz giltza deribatzen du
- `hash_uint64_block(m0, ..., m15, block_len)`: mezu-erregistroetan kargatutako bloke bakar baten konpresioa zero-esleipenik gabe egiten du, eta txikietatik handietarantz ordenatutako lehen 64 bitetako zenbaki osoa itzultzen du

### Bloke azpi-zuhaitzak eta paraleloko batuketak

- `hash_with(data, on_block, block_size?)`: 2-ren potentziako bloke-luzeran zehar ibiltzen da, bloke bakoitzeko `(offset, block_len, sub_hash)` itzultzen duena, eta erro-hashea itzultzen du
- `hash_blocks(data, block_size?)`: `(root_hash, block_hashes)` tupla itzultzen du
- `part_hash(offset, is_only, data, block_size?)`: `offset`-arekin lerrokatutako datu-bloke bakar baten azpi-hashea independentean kalkulatzen du (luzera osoa bloke batenekoa edo txikiagoa bada, ezarri `is_only = true`)
- `merge_root(hashes)`: bloke bakoitzeko azpi-hash ordenatuak behin bakarrik batuz erro-laburpena berrezartzen du
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()`, azpi-hashak fluxu bidez eta pixkanaka batzeko

### Fluxu bidezko kalkulua eta konstanteak

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: hainbat motatako hashing-fluxugailuak sortzeko
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: `BytesView` datuak pixkanaka gehitzeko, laburpena ateratzeko edo egoera berrezartzeko
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: luzera estandarreko konstanteak
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength`; `message()` metodoa eskaintzen du

## Errendimendu-ebaluazioa

${ ./bench.md }

Balorazioetarako kode-iturria eta grafikoak sortzeko escriptuak [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench) direktorioan daude.
