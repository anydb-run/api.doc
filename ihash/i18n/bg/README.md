# ihash

Библиотека за висококоростно хашване, XOF и прескачаеми ключови потоци, базирана на AES раундови функции и многопластово SIMD дървовидно свиване; поведението е съвместимо с протокола на Rust [ihash](https://github.com/u220/ihash), а всички целеви бекендове осигуряват битово еднакви изходи.

Нативните цели използват ARMv8 Crypto AES и x86_64 AVX-512 VAES / AES-NI (разпределяне по време на изпълнение; скаларният резервен вариант е съвместим с процесори без хардуерни инструкции); Wasm целите активират SIMD128 VPERM AES; Wasm-GC и JS целите изпълняват T-Table AES без аллокации в купчината. Библиотеката предлага хешове с различни ширини, инкрементално хашване чрез `Hasher` и четец на ключови потоци `Stream`, поддържащ `seek` / `fork`.

## Примери за употреба

Включете в `moon.pkg`:

```moonbit
import {
  "anydb/api/ihash",
}
```

Изчисляване на хешове с различна битова дължина, инкрементално записване и извличане на детерминиран ключов поток:

```moonbit
// Еднократно изчисляване на 64-битови и 256-битови хешове
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// Инкрементално потоково записване на различни скалари и байтови срезове
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// Създаване на ключови потоци с произволно позициониране (seek) и разклоняване (fork)
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## Описание на интерфейса

### Изчисляване на хешове

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: приемат `BytesView` без копиране и опционално задават `seed` за изчисляване на хешове с различна ширина в little-endian формат
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: интерфейси за хеш без копиране за `FixedArray[Byte]`

### Инкрементално записване и ключови потоци

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## Оценка на производителността

${ ./bench.md }

Изходният код за бенчмаркиране и скриптът за графики са налични в [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench).
