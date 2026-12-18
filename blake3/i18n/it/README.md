# blake3

BLAKE3: libreria per l'hashing crittografico e la verifica degli alberi di Merkle a blocchi, con interfacce e comportamento compatibili con la specifica Rust [b3_tree](https://github.com/u220/b3_tree).

Supporta l'hashing monouso, il riepilogo incrementale in streaming, l'output esteso a lunghezza arbitraria (XOF), l'autenticazione di messaggi con chiave, la derivazione di chiavi da contesto, le callback per l'hash parziale di ogni blocco e la fusione incrementale dei blocchi in streaming (`Merger`). Per i target Native abilita l'estensione C distribuita con accelerazione ARMv8 NEON e x86_64 AVX-512F+BW / AVX2 in fase di esecuzione; per i target Wasm abilita la compressione parallela SIMD128; per i target Wasm-GC e JS esegue un'implementazione scalare a registri senza allocazioni.

## Esempi d'uso

Importare in `moon.pkg`:

```moonbit
import {
  "anydb/api/blake3",
}
```

Calcolo del riepilogo standard, dell'hash con chiave e della fusione incrementale per blocchi:

```moonbit
// Hash monouso standard e hash per slice
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// Autenticazione con chiave e derivazione di chiavi contestuali
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// Restituisce l'hash parziale di ogni blocco in un'unica passata, per riprendere da un punto interrotto e verificare i blocchi
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// Calcola separatamente l'hash parziale di un singolo blocco di dati a un dato offset, quindi fonde gli hash in ordine per ricostruire l'hash radice
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

Hashing incrementale in streaming, callback per l'hash parziale di ogni blocco e fusione in streaming della radice:

```moonbit
// Scrittura in streaming standard e output estendibile (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// Scrive dati in streaming e attiva la callback per l'hash parziale al confine di ogni blocco
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// Utilizza un fusiore in streaming per inserire gli hash parziali in ordine e ricostruire l'hash radice
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## Descrizione dell'interfaccia

### Digest di base e modalità con chiave

- `empty_hash()`: restituisce il riepilogo BLAKE3 standard corrispondente a un input vuoto
- `hash(data)`: calcola il riepilogo standard di un `BytesView`
- `hash_xof(data, out_len)`: genera un digest con output estendibile della lunghezza specificata in byte
- `keyed_hash(key, data)`: calcola un BLAKE3-MAC utilizzando una chiave
- `derive_key(context, key_material)`: deriva una chiave a partire da una stringa di contesto con separazione di dominio
- `hash_uint64_block(m0, ..., m15, block_len)`: esegue una compressione senza allocazioni su un singolo blocco caricato nei registri del messaggio e restituisce i primi 64 bit interi in ordine little-endian

### Alberi a blocchi e fusione parallela

- `hash_with(data, on_block, block_size?)`: percorre i blocchi secondo una dimensione di blocco pari a una potenza di due, restituisce per ogni blocco `(offset, block_len, sub_hash)` e infine l'hash radice
- `hash_blocks(data, block_size?)`: restituisce una tupla `(root_hash, block_hashes)`
- `part_hash(offset, is_only, data, block_size?)`: calcola separatamente l'hash parziale di un singolo blocco di dati allineato a `offset` (impostare `is_only = true` se la lunghezza totale non supera quella di un singolo blocco)
- `merge_root(hashes)`: fonde in un'unica operazione gli hash parziali dei blocchi, ordinati, per ricostruire il riepilogo radice
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()`, per la fusione incrementale in streaming degli hash parziali

### Calcolo incrementale in streaming e costanti

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: costruisce vari tipi di hasher in streaming
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: aggiunge dati incrementali da un `BytesView`, estrae il riepilogo o azzera lo stato
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: costanti per le lunghezze standard
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength`, con metodo `message()`

## Valutazione delle prestazioni

${ ./bench.md }

Il codice sorgente per le valutazioni e gli script per la generazione dei grafici si trovano in [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench).
