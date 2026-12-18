# blake3

BLAKE3 este o bibliotecă pentru hash-uri criptografice și verificarea subarborelui Merkle pe blocuri, cu interfețe și comportament compatibile cu specificația Rust [b3_tree](https://github.com/u220/b3_tree).

Suportă hash-uri unice, rezumate incrementale în flux, ieșiri extinse de lungime arbitrară XOF, autentificarea mesajelor cu cheie, derivarea de chei din contexte, apeluri la sub-hash-ul fiecărui bloc și fuziunea blocurilor în flux (`Merger`); pentru țintele Native, activează extensiile C distribuite la rulare cu ARMv8 NEON și x86_64 AVX-512F+BW / AVX2; pentru țintele Wasm, activează compresia paralelă SIMD128; pentru țintele Wasm-GC și JS, rulează o implementare scalară fără alocări, pe registre.

## Exemple de utilizare

Importați în `moon.pkg`:

```moonbit
import {
  "anydb/api/blake3",
}
```

Calculați rezumate standard, hash-uri cu cheie și fuziuni incrementale pe blocuri:

```moonbit
// Hashare unică standard și hashare pe secvențe
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// Autentificare cu cheie și derivare de chei din context
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// Afișează sub-hash-ul fiecărui bloc într-o singură trecere, pentru reluarea de la un punct de oprire și verificarea blocurilor
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// Calculează independent sub-hash-ul unui singur bloc de date la un decalaj dat, apoi fuzionează-le în ordine pentru a reconstrui hash-ul rădăcină
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

Hash incremental în flux, apeluri la sub-hash-ul fiecărui bloc și fuziune a rădăcinii în flux:

```moonbit
// Scriere în flux standard și ieșire extensibilă (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// Scrie în flux și declanșează apeluri la sub-hash-uri la limitele blocurilor
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// Folosește un fuzionator în flux pentru a introduce sub-hash-urile în ordine și a reconstrui hash-ul rădăcină
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## Descrierea interfeței

### Rezumate de bază și moduri cu cheie

- `empty_hash()`: returnează rezumatul standard BLAKE3 pentru o intrare goală
- `hash(data)`: calculează rezumatul standard pentru un `BytesView`
- `hash_xof(data, out_len)`: generează un rezumat cu ieșire extensibilă de lungimea specificată în octeți
- `keyed_hash(key, data)`: calculează un BLAKE3-MAC folosind o cheie
- `derive_key(context, key_material)`: derivă o cheie pe baza unui șir de caractere de context pentru separarea domeniilor
- `hash_uint64_block(m0, ..., m15, block_len)`: execută compresia fără alocări pe un singur bloc încărcat în registrele de mesaj și returnează primii 64 de biți ca întreg în ordine little-endian

### Subarbori pe blocuri și fuziune paralelă

- `hash_with(data, on_block, block_size?)`: parcurge datele folosind o dimensiune a blocului care este o putere a lui 2, afișează pentru fiecare bloc `(offset, block_len, sub_hash)` și returnează hash-ul rădăcină
- `hash_blocks(data, block_size?)`: returnează un tuplu `(root_hash, block_hashes)`
- `part_hash(offset, is_only, data, block_size?)`: calculează independent sub-hash-ul unui singur bloc de date aliniat la `offset` (setați `is_only = true` dacă lungimea totală nu depășește dimensiunea unui bloc)
- `merge_root(hashes)`: fuzionează dintr-o singură mișcare sub-hash-urile ordonate ale blocurilor pentru a reconstrui rezumatul rădăcină
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()` — fuzionează sub-hash-urile incremental în flux

### Calcul incremental în flux și constante

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: construiesc diverse tipuri de hashere în flux
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: adaugă incremental date de tip `BytesView`, extrag rezumatul sau resetează starea
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: constante pentru lungimile standard
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength`, cu metoda `message()`

## Evaluarea performanței

${ ./bench.md }

Codul sursă pentru evaluări și scripturile de desenare se găsesc în [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench).
