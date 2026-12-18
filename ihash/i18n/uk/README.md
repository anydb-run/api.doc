# ihash

Швидка бібліотека хешування, XOF і керованого переходу потоку ключів на основі раундових функцій AES та багаторівневого деревного згортання SIMD; поведінка сумісна з протоколом Rust [ihash](https://github.com/u220/ihash), а вихідні біти збігаються для всіх цілей бекенду.

Для нативних цілей використовуються ARMv8 Crypto AES та x86_64 AVX-512 VAES / AES-NI (розподіл під час виконання, скалярний резерв для процесорів без апаратних інструкцій); для Wasm увімкнено SIMD128 VPERM AES; для Wasm-GC і JS застосовується T-Table AES без виділення пам'яті на купі. Бібліотека надає хеші різної розрядності, інкрементне хешування через `Hasher` і читач потоку ключів `Stream` із підтримкою `seek` / `fork`.

## Приклади використання

Додайте до `moon.pkg`:

```moonbit
import {
  "anydb/api/ihash",
}
```

Обчислення хешів різної розрядності, інкрементний запис і отримання детермінованого потоку ключів:

```moonbit
// Обчислення хешів на 64 і 256 бітів за один прохід
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// Інкрементний потоковий запис різних скалярів і байтових зрізів
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// Створення потоку ключів із довільним позиціюванням (seek) і розгалуженням (fork)
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## Опис інтерфейсів

### Обчислення хешів

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: приймають `BytesView` без копіювання та необов'язковий `seed`, обчислюючи хеші різної розрядності в малому ендіані
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: інтерфейси хешування без копіювання для `FixedArray[Byte]`

### Інкрементний запис і потокові ключі

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## Оцінювання продуктивності

${ ./bench.md }

Вихідний код оцінювання та скрипти для побудови графіків див. у [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench).
