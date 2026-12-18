# blake3

BLAKE3 kriptogrāfiskās hašēšanas un bloku Merkle apakškoku validācijas bibliotēka, kuras saskarne un darbība ir saderīga ar Rust [b3_tree](https://github.com/u220/b3_tree) specifikāciju.

Atbalsta vienreizēju hašēšanu, straumējošu inkrementālo kontu, XOF jebkura garuma paplašināto izeju, atslēgas ziņojumu autentifikāciju, konteksta atslēgu izveidi, apakšhašu atgriezeniskos izsaukumus katram blokam un straumējošu bloku apvienošanu (`Merger`). Native mērķplatformās tiek izmantota ARMv8 NEON un x86_64 AVX-512F+BW / AVX2 izpildlaika izplatīšana ar C paplašinājumiem; Wasm mērķplatformās tiek izmantota SIMD128 paralēlā saspiešana; Wasm-GC un JS mērķplatformās darbojas bez papildu atmiņas piesaistes skalāro reģistru implementācija.

## Lietošanas piemēri

Ievietojiet `moon.pkg`:

```moonbit
import {
  "anydb/api/blake3",
}
```

Aprēķināt standarta kontu, atslēgas hašu un inkrementāli apvienot pēc blokiem:

```moonbit
// Standarta vienreizēja hašēšana un šķēluma hašēšana
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// Atslēgas autentifikācija un konteksta atslēgu izveide
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// Vienreizēji izvadīt katra bloka apakšhašu, lai turpinātu no pārtraukuma vietas un validētu blokus
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// Neatkarīgi aprēķināt apakšhašu konkrētajā nobīdē esošajam datu blokam, pēc tam secīgi apvienot, lai atjaunotu saknes hašu
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

Straumējoša inkrementālā hašēšana, apakšhašu atgriezeniskie izsaukumi katram blokam un straumējoša saknes apvienošana:

```moonbit
// Standarta straumveida ierakstīšana un paplašināmā izvade (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// Straumējoši rakstīt datus un bloku robežās izraisīt apakšhašu atgriezeniskos izsaukumus
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// Izmantot straumējošu apvienotāju, lai secīgi pievienotu apakšhašas un atjaunotu saknes hašu
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## Saskarnes apraksts

### Pamata kopsavilkums un atslēgas režīmi

- `empty_hash()`: atgriež standarta BLAKE3 kontu tukšai ievadei
- `hash(data)`: aprēķina `BytesView` standarta kontu
- `hash_xof(data, out_len)`: ģenerē paplašināmās izvades kopsavilkumu ar norādīto baitu garumu
- `keyed_hash(key, data)`: izmanto atslēgu, lai aprēķinātu BLAKE3-MAC
- `derive_key(context, key_material)`: izveido atslēgu, pamatojoties uz domēna nošķiršanas konteksta virkni
- `hash_uint64_block(m0, ..., m15, block_len)`: bez papildu atmiņas piesaistes saspiež vienā blokā ievietoto ziņojumu un atgriež pirmos 64 bitus mazā kārtā

### Bloku apakškoki un paralēla apvienošana

- `hash_with(data, on_block, block_size?)`: iterē pa blokiem ar 2 pakāpes bloku izmēru, izvadot katru `(offset, block_len, sub_hash)` un atgriežot saknes hašu
- `hash_blocks(data, block_size?)`: atgriež `(root_hash, block_hashes)` kārpu
- `part_hash(offset, is_only, data, block_size?)`: neatkarīgi aprēķina apakšhašu blokam, kas sākas nobīdē `offset` (ja kopējais garums nepārsniedz viena bloka garumu, iestatīt `is_only = true`)
- `merge_root(hashes)`: vienā reizē apvieno sakārtotas katra bloka apakšhašas, lai atjaunotu saknes kontu
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()` — straumējoša inkrementāla apakšhašu apvienošana

### Straumveida inkrementālais aprēķins un konstantes

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: dažādu straumējošu hašētāju izveide
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: inkrementāli pievienot `BytesView` datus, iegūt kontu vai atiestatīt stāvokli
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: standarta garuma konstantes
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength` — nodrošina metodi `message()`

## Veiktspējas novērtēšana

${ ./bench.md }

Novērtējuma avotkodu un diagrammu skriptus skatīt [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench).
