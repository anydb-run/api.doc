# ihash

AES раунддук функцияларына жана көп катмарлуу SIMD дарак сымал кысууга негизделген жогорку ылдамдыктагы хеш, XOF жана ыргытууга мүмкүн болгон ачкыч агымдарынын китепканасы; жүрүм-туруму Rust [ihash](https://github.com/u220/ihash) протоколуна дал келип, ар бир арка-тараптуу максаттагы чыгарылыш биттери бирдей.

Native максаттары ARMv8 Crypto AES жана x86_64 AVX-512 VAES / AES-NI колдонот (иштөө убактысында бөлүштүрүү; скалярдык резерв аппараттык буйруктары жок процессорлор менен шайкеш), Wasm максаты SIMD128 VPERM AES иштетет, Wasm-GC жана JS максаттары нөл heap бөлүштүрүүсүз T-Table AES иштетет. Ар кандай өлчөмдөгү хештерди, `Hasher` иштетиле берүүчү хешти жана `seek` / `fork` колдогон `Stream` ачкыч агым окурманды камсыздайт.

## Колдонуу мисалдары

`moon.pkg` файлына киргизүү:

```moonbit
import {
  "anydb/api/ihash",
}
```

Ар кандай биттик өлчөмдөгү хештерди эсептөө, иштетиле берүүчү жазуу жана детерминисттик ачкыч агымын чыгаруу:

```moonbit
// Бир жолу 64 бит жана 256 биттик хештерди эсептөө
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// Ар кандай скалярдык маанилерди жана байттык слайстарды агым аркылуу иштетиле берүүчү жазуу
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// Каалаган позицияга ыргытууга (seek) жана бутактоого (fork) мүмкүн болгон ачкыч агымын түзүү
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## Интерфейстер жөнүндө маалымат

### Хеш эсептөө

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: көчүрүүсүз `BytesView` кабыл алып, опция катары `seed` белгилейт жана ар кандай өлчөмдөгү little-endian хештерди эсептейт
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: `FixedArray[Byte]` үчүн көчүрүүсүз хеш интерфейстери

### Иштетиле берүүчү жазуу жана агымдык ачкычтар

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## Өндүрүмдүүлүктү баалоо

${ ./bench.md }

Баалоо үчүн булак коду жана график тартуу скрипттери [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench) бөлүмүндө жайгашкан.
