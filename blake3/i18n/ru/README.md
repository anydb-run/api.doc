# blake3

Библиотека криптографического хэширования BLAKE3 с проверкой блоков по поддеревьям Меркла; интерфейс и поведение совместимы со спецификацией Rust [b3_tree](https://github.com/u220/b3_tree).

Поддерживает одноразовое хэширование, потоковые инкрементные дайджесты, XOF-выход произвольной длины, аутентификацию сообщений с ключом, производную ключа из контекста, обратные вызовы для подхэшей блоков и потоковое слияние блоков (`Merger`). Для нативных целевых платформ — распределение C-расширений во время выполнения (ARMv8 NEON, x86_64 AVX-512F+BW / AVX2); для Wasm — параллельное сжатие SIMD128; для Wasm-GC и JS — скалярная реализация в регистрах без выделения памяти.

## Примеры использования

Подключите в `moon.pkg`:

```moonbit
import {
  "anydb/api/blake3",
}
```

Вычисление стандартного дайджеста, хэша с ключом и инкрементного слияния по блокам:

```moonbit
// Однократное стандартное хэширование и хэширование среза
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// Аутентификация с ключом и производная от контекста ключевая информация
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// Одноразовый вывод подхэша каждого блока для возобновления с контрольной точки и поблоковой проверки
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// Независимое вычисление подхэша одного блока данных по смещению, затем упорядоченное слияние для восстановления корневого хэша
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

Потоковое инкрементное хэширование, обратные вызовы для подхэшей блоков и потоковое слияние в корневой хэш:

```moonbit
// Стандартная потоковая запись и расширяемый выход (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// Потоковая запись с вызовом обратных вызовов подхэшей на границах блоков
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// Потоковое слияние: последовательное добавление подхэшей для восстановления корневого хэша
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## Описание интерфейса

### Базовые дайджесты и режимы с ключом

- `empty_hash()`: возвращает стандартный дайджест BLAKE3 для пустого входа
- `hash(data)`: вычисляет стандартный дайджест для `BytesView`
- `hash_xof(data, out_len)`: генерирует расширяемый выходной дайджест заданной длины в байтах
- `keyed_hash(key, data)`: вычисляет BLAKE3-MAC с использованием ключа
- `derive_key(context, key_material)`: выводит ключ на основе строки контекста с разделением доменов
- `hash_uint64_block(m0, ..., m15, block_len)`: выполняет сжатие без выделения памяти для одного блока, загруженного в регистры сообщения, и возвращает первые 64 бита в little-endian

### Поддеревья блоков и параллельное слияние

- `hash_with(data, on_block, block_size?)`: обход с размером блока в степени 2, вывод для каждого блока `(offset, block_len, sub_hash)` и возврат корневого хэша
- `hash_blocks(data, block_size?)`: возвращает кортеж `(root_hash, block_hashes)`
- `part_hash(offset, is_only, data, block_size?)`: независимо вычисляет подхэш одного блока данных, выровненного по `offset` (если общая длина не превышает размер блока, установить `is_only = true`)
- `merge_root(hashes)`: одноразово сливает упорядоченные подхэши блоков и восстанавливает корневой дайджест
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()` — потоковое инкрементное слияние подхэшей

### Инкрементные вычисления потоком и константы

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: создание различных потоковых хэш-объектов
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: инкрементное добавление данных `BytesView`, извлечение дайджеста или сброс состояния
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: константы стандартных длин
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength`; предоставляет метод `message()`

## Оценка производительности

${ ./bench.md }

Исходный код для бенчмаркинга и скрипты построения графиков — в [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench).
