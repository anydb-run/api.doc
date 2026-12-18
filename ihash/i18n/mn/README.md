# ihash

AES-ийн дугуйн функц болон олон давхаргат SIMD модон хэлхээтэй хурдан хэш, XOF болон шилжих боломжтой түлхүүрийн урсгалын сан. Rust [ihash](https://github.com/u220/ihash) протоколтой нийцсэн ажиллагаатай, бүх арын байршилд ижил битийн гаралт өгнө.

Native байршилд ARMv8 Crypto AES болон x86_64 AVX-512 VAES / AES-NI-г ашигладаг (гүйлгээний үед автоматаар ялгаж, аппарат зааваргүй процессорт скаляр хувилбараа буцна). Wasm байршилд SIMD128 VPERM AES-ийг идэвхжүүлж, Wasm-GC болон JS байршилд хуримтлалгүй T-Table AES-ийг ажиллуулна. Олон өргөнтэй хураангуйлал, `Hasher`-ын нэмэгдэн хэшлэх боломж, `seek` / `fork`-ыг дэмждэг `Stream` түлхүүрийн урсгалын уншигчийг санал болгоно.

## Хэрэглээний жишээ

`moon.pkg`-д оруулна:

```moonbit
import {
  "anydb/api/ihash",
}
```

Өөр өөр битийн өргөнтэй хураангуйлал тооцоолох, нэмэгдэн бичих болон тогтвортой түлхүүрийн урсгал гарган авах:

```moonbit
// Нэг удаагаар 64 бит болон 256 битийн хураангуйлал тооцоолох
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// Өөр өөр скаляр болон байтын хэрчмийг урсгалаар нэмэгдэн бичих
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// Санамсаргүй байрлалд шилжих (seek) болон салаа гаргах (fork) боломжтой түлхүүрийн урсгал үүсгэх
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## Интерфейсийн тайлбар

### Хураангуйлал тооцоолох

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: хуулалтгүй `BytesView` хүлээн авч, сонгож болох `seed`-ээр өөр өөр өргөнтэй бага эгнээтэй хураангуйлал тооцоолно
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: `FixedArray[Byte]`-д зориулсан хуулалтгүй хураангуйлалын интерфейс

### Нэмэгдэн бичих болон урсгал түлхүүр

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## Гүйцэтгэлийн үнэлгээ

${ ./bench.md }

Үнэлгээний эх код болон график зурах скрипт [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench)-д байна.
