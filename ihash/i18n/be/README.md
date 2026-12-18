# ihash

Хуткая бібліятэка хэшавання, XOF і ключавых патокаў з выпадковым доступам, заснаваная на функцыі раўнду AES і шматузроўневай SIMD-дрэвападобнай згортцы; паводзіны супадаюць з пратаколам Rust [ihash](https://github.com/u220/ihash), выхадныя біты аднолькавыя ва ўсіх мэтах бэкэнда.

Для мэт Native выкарыстоўваюцца ARMv8 Crypto AES і x86_64 AVX-512 VAES / AES-NI (размеркаванне падчас выканання, скалярны запасны варыянт сумяшчальны з працэсарамі без апаратных інструкцый); для мэт Wasm уключана SIMD128 VPERM AES; для мэт Wasm-GC і JS выкарыстоўваецца T-Table AES без выдзялення кучы; даступныя хэшы рознай разраднасці, інкрементнае хэшаванне праз `Hasher` і чытальнік ключавых патокаў `Stream` з падтрымкай `seek` / `fork`.

## Прыклад выкарыстання

Падключыце ў `moon.pkg`:

```moonbit
import {
  "anydb/api/ihash",
}
```

Вылічэнне хэшаў рознай разраднасці, інкрементны запіс і вывод дэтэрмінаванага ключавога патоку:

```moonbit
// Адначасовае вылічэнне 64-бітавага і 256-бітавага хэшаў
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// Інкрементны патокавы запіс розных скаляраў і байтовых зрэзаў
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// Стварэнне ключавога патоку з выпадковым доступам (seek) і галінаваннем (fork)
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## Апісанне інтэрфейсаў

### Вылічэнне хэшаў

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: прымаюць `BytesView` без капіравання і апцыянальны `seed`, вылічаюць хэшы рознай разраднасці ў малым эндаване
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: інтэрфейсы хэшавання без капіравання для `FixedArray[Byte]`

### Інкрементны запіс і патокавыя ключы

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## Ацэнка прадукцыйнасці

${ ./bench.md }

Прыкладовы код ацэнкі і сцэнары пабудовы графікаў знаходзяцца ў [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench).
