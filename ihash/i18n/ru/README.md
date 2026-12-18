# ihash

Высокоскоростная библиотека хэширования, XOF и потоков ключей с возможностью перехода на основе раундовых функций AES и многоуровневого древовидного свёртывания SIMD; поведение соответствует протоколу Rust [ihash](https://github.com/u220/ihash), выходные биты всех целевых платформ совпадают.

Нативные целевые платформы используют ARMv8 Crypto AES и x86_64 AVX-512 VAES / AES-NI (выбор на этапе выполнения, скалярный резервный режим для процессоров без аппаратных инструкций); Wasm использует SIMD128 VPERM AES, Wasm-GC и JS — T-Table AES без выделения памяти в куче. Библиотека предоставляет хэши различной разрядности, инкрементальное хэширование через `Hasher` и считыватель потоков ключей `Stream` с поддержкой `seek` / `fork`.

## Пример использования

Подключите в `moon.pkg`:

```moonbit
import {
  "anydb/api/ihash",
}
```

Вычислите хэши различной разрядности, выполните инкрементальную запись и создайте детерминированный поток ключей:

```moonbit
// Однократное вычисление хэшей на 64 и 256 бит
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// Инкрементальная потоковая запись различных скаляров и срезов байтов
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// Создание потока ключей со случайным доступом (seek) и ветвлением (fork)
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## Описание интерфейсов

### Вычисление хэшей

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: принимают `BytesView` без копирования и опциональный `seed`, вычисляют хэши различной разрядности в формате little-endian
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: интерфейсы для вычисления хэшей без копирования на основе `FixedArray[Byte]`

### Инкрементальная запись и потоковые ключи

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## Оценка производительности

${ ./bench.md }

Исходный код для тестов и скрипты построения графиков — в [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench).
