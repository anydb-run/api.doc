# ihash

AES raund funksiyalari va koʻp qatlamli SIMD daraxtsimon yigʻish asosidagi yuqori tezlikdagi xesh, XOF va oʻtish mumkin boʻlgan kalit oqimi kutubxonasi; xatti-harakati Rust [ihash](https://github.com/u220/ihash) protokoli bilan muvofiqlashtirilgan, barcha backend maqsadlarda bitlar jihatidan bir xil natija beradi.

Native maqsad ARMv8 Crypto AES va x86_64 AVX-512 VAES / AES-NI dan foydalanadi (ish vaqtida tanlanadi, vektorli koʻrsatmalari yoʻq protsessorlar uchun skalyar zaxira varianti mavjud); Wasm maqsadi SIMD128 VPERM AES ni yoqadi, Wasm-GC va JS maqsadlari esa noldan yigʻma joylashtirish bilan ishlaydigan T-Table AES dan foydalanadi. Kutubxona turli uzunlikdagi xeshlarni, `Hasher` orqali bosqichma-bosqich xeshlashni, shuningdek `seek` / `fork` ni qoʻllab-quvvatlaydigan `Stream` kalit oqimi oʻquvchisini taqdim etadi.

## Foydalanish misoli

`moon.pkg` ichiga kiritish:

```moonbit
import {
  "anydb/api/ihash",
}
```

Turli bit uzunliklaridagi xeshlarni hisoblash, bosqichma-bosqich yozish va deterministik kalit oqimini hosil qilish:

```moonbit
// Bir martada 64 bitli va 256 bitli xeshlarni hisoblash
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// Turli skalyar qiymatlar va bayt kesimlarini oqim tarzida bosqichma-bosqich yozish
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// Tasodifiy joylashuvga oʻtish (seek) va shoxlanish (fork) imkonini beruvchi kalit oqimini yaratish
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## Interfeys tavsifi

### Xesh hisoblash

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: koʻchirishsiz `BytesView` ni qabul qiladi va ixtiyoriy `seed` belgilanishi mumkin; turli kenglikdagi little-endian xeshlarni hisoblaydi
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: `FixedArray[Byte]` uchun koʻchirishsiz xeshlash interfeyslari

### Bosqichma-bosqich yozish va oqimli kalitlar

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## Unumdorlik baholashi

${ ./bench.md }

Baholash uchun manba kodlari va grafik chizish skriptlari [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench) da mavjud.
