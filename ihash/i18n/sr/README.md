# ihash

Библиотека за брзо хешовање, XOF и прескачивљиве клучне токове заснована на AES-овим рундним функцијама и вишеслојном SIMD стабастом преклапању; понашање је усклађено са Rust [ihash](https://github.com/u220/ihash) протоколом, а сви backend циљеви дају идентичан битни излаз.

Нативни циљеви користе ARMv8 Crypto AES и x86_64 AVX-512 VAES / AES-NI (диспајнинг у време извршавања, скаларни fallback компатибилан са процесорима без хардверских инструкција); Wasm циљ користи SIMD128 VPERM AES, док Wasm-GC и JS циљеви извршавају T-Table AES без алокације на хели. Библиотека пружа сажетке различитих ширина, инкрементално хешовање преко `Hasher`-а и читач клучних токова `Stream` са подршком за `seek` / `fork`.

## Примери употребе

Увести у `moon.pkg`:

```moonbit
import {
  "anydb/api/ihash",
}
```

Израчунати сазетке различитих битних ширина, инкрементално уписивати податке и изводити детерминистичке клучне токове:

```moonbit
// Једнократно израчунати сазетке од 64 и 256 бита
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// Инкрементално уписивати различите скаларе и бајтне сечке путем тока
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// Креирати клучни ток који омогућава насумично позиционирање (seek) и гранање (fork)
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## Опис интерфејса

### Израчунавање сазетака

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: примају `BytesView` без копирања и, по избору, `seed`, те израчунавају сазетке различитих ширина у малом ендијанском формату
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: интерфејс за сазетке без копирања намењен `FixedArray[Byte]`

### Инкрементално уписивање и токови клучева

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## Оцена перформанси

${ ./bench.md }

Изворни код за оцењивање и скрипта за цртање графикона доступни су у [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench).
