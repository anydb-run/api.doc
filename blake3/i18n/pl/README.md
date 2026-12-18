# blake3

Biblioteka kryptograficznego haszowania BLAKE3 i weryfikacji poddrzew Merkle w blokach, z interfejsem i zachowaniem zgodnym ze specyfikacją Rust [b3_tree](https://github.com/u220/b3_tree).

Obsługuje jednorazowe haszowanie, przyrostowe podsumowania strumieniowe, wyjścia o dowolnej długości XOF, uwierzytelnianie wiadomości kluczem, wyprowadzanie kluczy z kontekstu, wywołania zwrotne dla podhaszów poszczególnych bloków oraz strumieniowe łączenie bloków (`Merger`). W celach natywnych włącza dystrybucję rozszerzeń C z wykorzystaniem ARMv8 NEON oraz x86_64 AVX-512F+BW / AVX2 w czasie wykonania; w celach Wasm włącza równoległą kompresję SIMD128; w celach Wasm-GC i JS uruchamia implementację skalarną bez alokacji, opartą na rejestrach.

## Przykłady użycia

Wprowadź do `moon.pkg`:

```moonbit
import {
  "anydb/api/blake3",
}
```

Obliczanie standardowych podsumowań, haszowania z kluczem oraz przyrostowego łączenia według bloków:

```moonbit
// Jednorazowe haszowanie standardowe i haszowanie wycinków
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// Uwierzytelnianie z kluczem i wyprowadzanie kluczy kontekstowych
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// Jednorazowo zwraca podhasze każdego bloku, co umożliwia wznowienie od punktu przerwania i weryfikację bloków
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// Niezależnie oblicza podhasz pojedynczego bloku danych na danym przesunięciu, a następnie uporządkowanie łączy je, odtwarzając hasz główny
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

Strumieniowe haszowanie przyrostowe, wywołania zwrotne dla podhaszów bloków oraz strumieniowe łączenie w hasz główny:

```moonbit
// Standardowe zapisy strumieniowe i wyjścia rozszerzalne (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// Strumieniowo zapisuje dane i wywołuje zwrotnie podhasze na granicach bloków
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// Używa strumieniowego łącznika do sekwencyjnego wprowadzania podhaszów w celu odtworzenia haszu głównego
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## Opis interfejsu

### Podstawowe podsumowania i tryby z kluczem

- `empty_hash()`: zwraca standardowe podsumowanie BLAKE3 dla pustego wejścia
- `hash(data)`: oblicza standardowe podsumowanie dla `BytesView`
- `hash_xof(data, out_len)`: generuje podsumowanie o zadanej liczbie bajtów w formie wyjścia rozszerzalnego
- `keyed_hash(key, data)`: oblicza BLAKE3-MAC przy użyciu klucza
- `derive_key(context, key_material)`: wyprowadza klucz na podstawie ciągu znaków kontekstu z separacją domeny
- `hash_uint64_block(m0, ..., m15, block_len)`: wykonuje kompresję bez alokacji dla pojedynczego bloku załadowanego do rejestrów wiadomości i zwraca 64-bitową liczbę całkowitą w porządku little-endian

### Poddrzewa blokowe i równoległe łączenie

- `hash_with(data, on_block, block_size?)`: iteruje po blokach o rozmiarach będących potęgami dwójki, zwraca dla każdego `(offset, block_len, sub_hash)` oraz hasz główny
- `hash_blocks(data, block_size?)`: zwraca krotkę `(root_hash, block_hashes)`
- `part_hash(offset, is_only, data, block_size?)`: niezależnie oblicza podhasz pojedynczego bloku danych wyrównanego do przesunięcia `offset` (gdy całkowita długość nie przekracza rozmiaru bloku, ustaw `is_only = true`)
- `merge_root(hashes)`: jednorazowo łączy uporządkowane podhasze bloków, odtwarzając podsumowanie główne
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()` – strumieniowe przyrostowe łączenie podhaszów

### Obliczenia przyrostowe strumieniowe i stałe

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: tworzy różne typy haszerów strumieniowych
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: przyrostowo dodaje dane typu `BytesView`, pobiera podsumowanie lub resetuje stan
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: stałe określające standardowe długości
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength` – zawiera metodę `message()`

## Ocena wydajności

${ ./bench.md }

Kod źródłowy testów i skrypty do rysowania wykresów znajdują się w [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench).
