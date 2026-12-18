# blake3

Библиотека за криптографско хеширање со BLAKE3 и проверка на Меркловите подјарми преку блокови, со интерфејс и однесување компатибилни со спецификацијата на Rust [b3_tree](https://github.com/u220/b3_tree).

Поддржува еднократно хеширање, инкрементални суми во текот на протокот, произволно долги проширени излезни податоци (XOF), потврдување на пораки со клуч, изведување клучеви од контекст, повратни повици за потхеширањето на секој блок и проточно спојување на блоковите (`Merger`). За Native-цели овозможува дистрибуција на C-екстензии што користат ARMv8 NEON и x86_64 AVX-512F+BW / AVX2 во runtime, за Wasm-цели овозможува паралелно компресирање со SIMD128, а за Wasm-GC и JS-цели користи скаларна регистрациска имплементација без алокации.

## Примери за употреба

Внесете го во `moon.pkg`:

```moonbit
import {
  "anydb/api/blake3",
}
```

Пресметување на стандардната сума, хеширање со клуч и инкрементално спојување по блокови:

```moonbit
// Стандардно еднократно хеширање и хеширање на исечоци
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// Потврдување со клуч и изведување клучеви од контекст
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// Еднократно ги издава потхеширањата на секој блок, за продолжување од прекинати места и проверка на блокови
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// Самостојно го пресметува потхеширањето на еден блок на зададеното поместување, а потоа ги спојува по редослед за да се реконструира коренското хеширање
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

Проточно инкрементално хеширање, повратни повици за потхеширањето на секој блок и проточно спојување на коренот:

```moonbit
// Стандардно запишување во текот на протокот и проширен излез (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// Запишува во текот на протокот и ги активира повратните повици за потхеширање на границите на блоковите
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// Користи проточен спојувач за последователно да ги внесува потхеширањата и да го реконструира коренското хеширање
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## Опис на интерфејсот

### Основни резимеа и режими со клуч

- `empty_hash()`: ја враќа стандардната BLAKE3 сума за празен влез
- `hash(data)`: ја пресметува стандардната сума на `BytesView`
- `hash_xof(data, out_len)`：генерира екстензивен излезен хеш со зададена должина во бајти
- `keyed_hash(key, data)`: пресметува BLAKE3-MAC со користење клуч
- `derive_key(context, key_material)`: изведува клуч врз основа на контекстуална низа за одвојување на доменот
- `hash_uint64_block(m0, ..., m15, block_len)`: врши компресија без алокации врз еден блок вчитан во регистрите на пораката и ги враќа првите 64 бита како цел број во мал-ендијан редослед

### Блокови подјарми и паралелно спојување

- `hash_with(data, on_block, block_size?)`: ги обработува блоковите според големина што е степен на 2, го издава секој блок како `(offset, block_len, sub_hash)` и го враќа коренското хеширање
- `hash_blocks(data, block_size?)`: враќа кортеж `(root_hash, block_hashes)`
- `part_hash(offset, is_only, data, block_size?)`: самостојно го пресметува потхеширањето на еден блок податоци порамнет на `offset` (ако вкупната должина не ја надминува должината на еден блок, задајте `is_only = true`)
- `merge_root(hashes)`: еднократно ги спојува уредените потхеширања на сите блокови за да го реконструира коренското хеширање
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()` — проточно и инкрементално ги спојува потхеширањата

### Струјно инкрементално пресметување и константи

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: создаваат различни видови проточни хашери
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: инкрементално додаваат `BytesView`-податоци, извлекуваат сума или го ресетираат состојбата
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: константи за стандардните должини
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength`, со метод `message()`

## Оцена на перформансите

${ ./bench.md }

Изворниот код за тестирање и скриптите за цртање се наоѓаат во [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench).
