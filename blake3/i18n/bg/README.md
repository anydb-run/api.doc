# blake3

Библиотека за криптографски хеш BLAKE3 и проверка на дървета Меркл по блокове; интерфейсът и поведението са съвместими със спецификацията на Rust [b3_tree](https://github.com/u220/b3_tree).

Поддържа еднократен хеш, поточен инкрементален дайджест, XOF изход с произволна дължина, автентикация на съобщения с ключ, извеждане на ключове чрез контекст, обратни повиквания за подхеша на всеки блок и поточно обединяване на блокове (`Merger`); при Native целеви платформи активира C разширения с разпределение на ARMv8 NEON и x86_64 AVX-512F+BW / AVX2 в runtime; при Wasm целеви платформи активира SIMD128 паралелно компресиране; при Wasm-GC и JS целеви платформи изпълнява реализация с нулево разпределяне чрез скаларни регистри.

## Примери за употреба

Включване в `moon.pkg`:

```moonbit
import {
  "anydb/api/blake3",
}
```

Изчисляване на стандартен дайджест, хеш с ключ и инкрементално обединяване по блокове:

```moonbit
// Еднократно стандартно хеширане и хеширане на срезове
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// Удостоверяване с ключ и извеждане на ключ от контекст
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// Еднократно извеждане на подхеша на всеки блок; използвано за продължителен трансфер и проверка по блокове
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// Независимо изчисляване на подхеша на единичен блок данни на даден офсет, последвано от подредено обединяване за възстановяване на кореновия хеш
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

Поточно инкрементално хеширане, обратни повиквания за подхеша на всеки блок и поточно обединяване на кореновия хеш:

```moonbit
// Стандартно поточно записване и удължим изход (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// Поточно записване и задействане на обратни повиквания за подхешове при граници на блоковете
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// Използване на поточния обединител за последователно добавяне на подхешове и възстановяване на кореновия хеш
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## Описание на интерфейса

### Базови дайджести и режими с ключ

- `empty_hash()`: връща стандартния BLAKE3 дайджест за празен вход
- `hash(data)`: изчислява стандартния дайджест на `BytesView`
- `hash_xof(data, out_len)`: генерира удължим изходен дайджест със зададения брой байтове
- `keyed_hash(key, data)`: изчислява BLAKE3-MAC с ключ
- `derive_key(context, key_material)`: извежда ключ въз основа на контекстова низа за разделяне на домейна
- `hash_uint64_block(m0, ..., m15, block_len)`: извършва компресия без разпределяне на един блок, зареден в регистрите на съобщението, и връща първите 64 бита като цяло число в little-end ред

### Дървета по блокове и паралелно обединяване

- `hash_with(data, on_block, block_size?)`: обхожда данните с размер на блок, равен на степен на 2, извежда `(offset, block_len, sub_hash)` за всеки блок и връща кореновия хеш
- `hash_blocks(data, block_size?)`: връща кортеж `(root_hash, block_hashes)`
- `part_hash(offset, is_only, data, block_size?)`: независимо изчислява подхеша на единични данни, подравнени на `offset` (ако общата дължина не надвишава размер на един блок, задайте `is_only = true`)
- `merge_root(hashes)`: еднократно обединява подредените подхешове на блоковете и възстановява кореновия дайджест
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()` — поточно инкрементално обединяване на подхешове

### Инкрементално поточно изчисляване и константи

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: създаване на различни поточни хешери
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: инкрементално добавяне на данни от тип `BytesView`, извличане на дайджест или нулиране на състоянието
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: константи за стандартните дължини
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength` — предоставя метод `message()`

## Оценка на производителността

${ ./bench.md }

Изходният код за оценяване и скриптите за графики са в [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench).
