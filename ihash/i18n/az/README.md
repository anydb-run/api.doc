# ihash

AES dövr funksiyaları və çoxqatlı SIMD ağacvari yığıma əsaslanan yüksək sürətli həş, XOF və keçid edilə bilən açar axını kitabxanası; davranış baxımından Rust [ihash](https://github.com/u220/ihash) protokoluna uyğundur və bütün backend hədəflərində eyni bit çıxışını təmin edir.

Native hədəflər ARMv8 Crypto AES və x86_64 AVX-512 VAES / AES-NI-dən istifadə edir (çalışma zamanı seçim, skalyar geri dönüşüm aparat təlimatı olmayan prosessorlarla uyğunluq); Wasm hədəfi SIMD128 VPERM AES-i aktivləşdirir, Wasm-GC və JS hədəfləri sıfır yığın ayrılmalı T-Table AES işlədir. Kitabxana müxtəlif genişlikdə xülasələr, `Hasher` vasitəsilə artımlı həşləmə və `seek` / `fork` əməliyyatlarını dəstəkləyən `Stream` açar axını oxuyucusu təqdim edir.

## İstifadə nümunələri

`moon.pkg` faylında əlavə edin:

```moonbit
import {
  "anydb/api/ihash",
}
```

Müxtəlif bit genişliklərində xülasə hesablayın, artımlı yazın və deterministik açar axını törədin:

```moonbit
// 64 bit və 256 bit xülasələri birbaşa hesablayın
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// Müxtəlif skalyar qiymətləri və bayt dilimlərini artımlı axına yazın
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// Təsadüfi mövqeləndirmə (seek) və budaqlanma (fork) imkanı verən açar axını yaradın
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## Arayüz izahı

### Xülasə hesablaması

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: sıfır köçürməli `BytesView` qəbul edir, isteğe bağlı `seed` göstərilə bilər, müxtəlif genişlikdə little-endian xülasə hesablayır
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: `FixedArray[Byte]` üçün sıfır köçürməli xülasə arayüzü

### Artımlı yazma və axın açarları

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## Performans qiymətləndirməsi

${ ./bench.md }

Qiymətləndirmə mənbə kodu və qrafik hazırlama skripti [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench) ünvanında mövcuddur.
