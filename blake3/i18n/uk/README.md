# blake3

Криптографічна хеш-бібліотека BLAKE3 з підтримкою контрольних піддерев Меркла для блоків; інтерфейс і поведінка сумісні зі специфікацією Rust [b3_tree](https://github.com/u220/b3_tree).

Підтримує одноразове хешування, потокове інкрементальне узагальнення, XOF — розширення виведення довільної довжини, автентифікацію ключових повідомлень, виведення ключів на основі контексту, зворотний виклик підхешів для кожного блоку та потокове блокове злиття (`Merger`); для цілі Native активує C-розширення з розподіленням під час виконання (ARMv8 NEON та x86_64 AVX-512F+BW / AVX2), для цілі Wasm активує паралельний стиск SIMD128, для цілей Wasm-GC і JS запускає безалокаційну скалярну реалізацію реєстрів.

## Приклади використання

Імпортуйте в `moon.pkg`:

```moonbit
import {
  "anydb/api/blake3",
}
```

Обчислення стандартного узагальнення, хешування з ключом та інкрементального блокового злиття:

```moonbit
// Стандартне одноразове хешування та хешування зрізів
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// Ключова аутентифікація та виведення ключів на основі контексту
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// Одноразовий вивід підхешів для кожного блоку, використовується для поновлення розриваного завантаження та блокової перевірки
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// Незалежне обчислення підхешу одного блоку даних за вказаним зміщенням, потім впорядковане злиття для відновлення кореневого хешу
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

Потокове інкрементальне хешування, зворотний виклик підхешів для кожного блоку та потокове кореневоe злиття:

```moonbit
// Стандартне потокове записування та розширений вихід (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// Потокове записування та виклик підхешу на кордонах блоків
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// Використання потокового злиття для впорядкованого вставлення підхешів та відновлення кореневого хешу
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## Опис інтерфейсу

### Базові дайджести та ключові режими

- `empty_hash()`: повертає стандартне узагальнення BLAKE3 для порожнього введення
- `hash(data)`: обчислює стандартне узагальнення `BytesView`
- `hash_xof(data, out_len)`: генерує розширюваний вихідний дайджест заданої довжини в байтах
- `keyed_hash(key, data)`: обчислює BLAKE3-MAC за допомогою ключа
- `derive_key(context, key_material)`: виводить ключ на основі рядка контексту із розділенням доменів
- `hash_uint64_block(m0, ..., m15, block_len)`：виконує стиснення без виділення пам'яті для одного блоку, завантаженого в реєстри повідомлення, і повертає 64-бітове ціле число в порядку little-endian

### Піддерева блоків та паралельне об'єднання

- `hash_with(data, on_block, block_size?)`：проходить по блоках із розміром, що є степенем двійки, виводить для кожного блоку `(offset, block_len, sub_hash)` та повертає кореневий хеш
- `hash_blocks(data, block_size?)`：повертає кортеж `(root_hash, block_hashes)`
- `part_hash(offset, is_only, data, block_size?)`：незалежно обчислює підхеш для даних одного блоку, вирівняного за `offset` (якщо загальна довжина не перевищує розмір блоку, встановіть `is_only = true`)
- `merge_root(hashes)`：одноразово зливає впорядковані підхеши блоків для відновлення кореневого дайджесту
- `Merger`：`Merger()`、`push(sub_hash)`、`finalize()`、`reset()`、`count()`、`is_empty()`，потокове інкрементне злиття підхешів

### Інкрементне обчислення потоковим способом і константи

- `Hasher(block_size?)`、`Hasher::keyed(key, block_size?)`、`Hasher::derive_key(context, block_size?)`、`Hasher::with_callback(on_block, block_size?)`：створюють різні типи потокових хешувальників
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`：інкрементно додають дані `BytesView`, витягують дайджест або скидають стан
- `OUT_LEN`、`KEY_LEN`、`CHUNK_LEN`、`MIN_SIZE`：стандартні константи довжини
- `Blake3Error`：`InvalidBlockSize`、`InvalidOffset`、`InvalidLength`，надає метод `message()`

## Оцінювання продуктивності

${ ./bench.md }

Джерельний код оцінювання та скрипти побудови графіків — див. [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench).
