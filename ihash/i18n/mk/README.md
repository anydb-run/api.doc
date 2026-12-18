# ihash

Библиотека за брзо хеширање, XOF и прескокнувачки клучни струи, заснована на AES-ротациони функции и повеќеслојно SIMD-дрво-сложување; однесувањето е усогласено со Rust [ihash](https://github.com/u220/ihash) протоколот, а излезните битови се идентични за сите позадни цели.

Нативните цели користат ARMv8 Crypto AES и x86_64 AVX-512 VAES / AES-NI (дистрибуција во време на извршување, со скаларно повратно приспособување за процесори без хардверски инструкции); Wasm целите овозможуваат SIMD128 VPERM AES, а Wasm-GC и JS целите извршуваат T-Table AES без алокација на купот. Обезбедени се суми со повеќе ширини, инкрементално хеширање преку `Hasher` и читач на клучни струи `Stream` со поддршка за `seek` / `fork`.

## Примери за употреба

Внесете го во `moon.pkg`:

```moonbit
import {
  "anydb/api/ihash",
}
```

Пресметајте суми со различни бит-ширини, инкрементално запишувајте и изведете детерминистички клучни струи:

```moonbit
// Еднократно пресметајте суми од 64 и 256 бита
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// Инкрементално запишувајте во струја различни скалари и бајт-сечки
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// Создајте клучна струја со произволен пристап (seek) и гранкање (fork)
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## Опис на интерфејсот

### Пресметување суми

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: примаат `BytesView` без копирање и, по избор, зададен `seed`, и пресметуваат суми со различни ширини во малоендијански формат
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: интерфејси за пресметување суми без копирање наменети за `FixedArray[Byte]`

### Инкрементално запишување и струјни клучеви

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## Перформанси

${ ./bench.md }

Изворниот код за тестирање и скриптите за цртање се наоѓаат во [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench).
