# ihash

AES раунд-функцияләренә һәм күп катламлы SIMD агач формасындагы җыю ысулына нигезләнгән тиз хэш, XOF һәм үтәк йөрү мөмкинлеге булган ачым агымы китапханәсе; эш рәвеше Rust [ihash](https://github.com/u220/ihash) протоколына туры килә, барлык бәкенд максатларында чыгу битләре бер үк.

Native максатлары ARMv8 Crypto AES һәм x86_64 AVX-512 VAES / AES-NI куллана (эш вакытында бүлеп җибәрү, аппарат күрсәтмәләре юк дигән процессорлар өчен скаляр резерв), Wasm максаты SIMD128 VPERM AES активлый, Wasm-GC һәм JS максатлары исә нуль heap бүленеше белән T-Table AES эшләтә; төрле киңлектәге суммаларны, `Hasher` инкременталь хэшлауны, шулай ук `seek` / `fork` яраулы `Stream` ачым агымы укучысын тәкъдим итә.

## Куллану мисалы

`moon.pkg` эченә кертегез:

```moonbit
import {
  "anydb/api/ihash",
}
```

Төрле бит киңлегендәге суммаларны исәпләү, инкременталь языу һәм детерминистик ачым агымын ясау:

```moonbit
// Берьюлы 64 бит һәм 256 бит суммаларны исәпләү
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// Төрле скалярларны һәм байтлар слайсларын агым рәвешендә инкременталь языу
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// Очраклы урын билгеләү (seek) һәм тармаклау (fork) мөмкинлеге булган ачым агымын булдыру
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## Интерфейс аңлатмасы

### Сумма исәпләү

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: күчермәсез `BytesView` кабул итә, теләсәк `seed` билгеләргә мөмкинлек бирә, төрле киңлектәге кечкенә-эндлиан суммаларны исәпли
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: `FixedArray[Byte]` өчен күчермәсез сумма исәпләү интерфейсе

### Инкременталь языу һәм агымлы ачымнар

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## Җитештерүчәнлек бәяләүе

${ ./bench.md }

Бәяләү чыганак коды һәм графиклар ясау скриптлары [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench) бүлегендә.
