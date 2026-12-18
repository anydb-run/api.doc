# ihash

បណ្ណាធិការសម្រាប់ហាស៍ល្បឿនខ្ពស់ XOF និងលំហូរគន្លឹះដែលអាចរំលងបាន ផ្អែកលើអនុគមន៍រោង AES និងការបត់រាងដើម SIMD ច្រើនស្រទាប់ មានឥរិយាបថស្របតាមពិធីការ [ihash](https://github.com/u220/ihash) របស់ Rust ហើយផលលុតលាស់ប៊ីតនៃគោលដៅក្រោយផ្នែកនីមួយៗស្របគ្នា។

គោលដៅ Native ប្រើ ARMv8 Crypto AES និង x86_64 AVX-512 VAES / AES-NI (ចែកចាយនៅពេលដំណើរការ ប្រើការវិលត្រឡប់តាមបែបស្កាលែរដើម្បីឱ្យស៊ីសង្វាក់នឹងប្រព័ន្ធដែលគ្មានបញ្ជាដែក) គោលដៅ Wasm បើកប្រើ SIMD128 VPERM AES ហើយគោលដៅ Wasm-GC និង JS ដំណើរការ T-Table AES ដោយគ្មានការកំណត់ទំហំ heap ផ្តល់នូវសង្ខេបទំហំជាច្រើន ហាស៍បន្ថែមតាមជំហាន `Hasher` និងអ្នកអានលំហូរគន្លឹះ `Stream` ដែលគាំទ្រ `seek` / `fork`។

## ឧទាហរណ៍ប្រើប្រាស់

នាំចូលក្នុង `moon.pkg`៖

```moonbit
import {
  "anydb/api/ihash",
}
```

គណនាសង្ខេបទំហំជាច្រើន ការសរសេរបន្ថែមតាមជំហាន និងបង្កើតលំហូរគន្លឹះដែលកំណត់ជាក់លាក់៖

```moonbit
// គណនាសង្ខេប 64 ប៊ីត និង 256 ប៊ីតក្នុងពេលតែមួយ
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// សរសេរតាមលំហូរបន្ថែមតាមជំហានសម្រាប់តម្លៃស្កាលែរ និងស្លាយស់បៃត៍ជាច្រើន
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// បង្កើតលំហូរគន្លឹះដែលអាចកំណត់ទីតាំងដោយចៃដន្យ (seek) និងបំបែក (fork)
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## ការពិពណ៌នាអំពីចំណុចប្រទាក់

### ការគណនាសង្ខេប

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`៖ ទទួល `BytesView` ដែលមិនចាំបាច់ចម្លង និងអាចកំណត់ `seed` ជាជម្រើស ដើម្បីគណនាសង្ខេបទំហំខុសៗគ្នាតាមបែប little-endian
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`៖ ចំណុចប្រទាក់សង្ខេបដែលមិនចាំបាច់ចម្លងសម្រាប់ `FixedArray[Byte]`

### ការសរសេរបន្ថែមតាមជំហាន និងលំហូរគន្លឹះ

- `Hasher`៖ `Hasher(seed?)`、`reset()`、`write_byte`、`write_uint16`、`write_uint32`、`write_uint64`、`write_uint128`、`update(view)`、`finalize`、`finalize_uint128`
- `Stream`៖ `Stream(data, seed?)`、`from_root(root)`、`root()`、`position()`、`seek(pos)`、`fork(label)`、`fill(dst, offset?, length?)`、`fill_uint64(dst, offset?, length?)`、`xor_in_place(buf, offset?, length?)`、`next_uint64()`

## ការវាយតម្លៃប្រសិទ្ធភាព

${ ./bench.md }

កូដប្រភពសម្រាប់វាយតម្លៃ និងស្គ្រីបគូរតាមផ្លូវ [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench)។
