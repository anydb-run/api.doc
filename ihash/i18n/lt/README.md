# ihash

Aukšto našumo maišos, XOF ir šuoliuojamų raktų srautų biblioteka, pagrįsta AES ratų funkcijomis ir daugiasluoksne SIMD medine redukcija; elgsena atitinka Rust [ihash](https://github.com/u220/ihash) protokolą, o visų galinių tikslų išvesties bitai yra identiški.

Native tikslams naudojami ARMv8 Crypto AES ir x86_64 AVX-512 VAES / AES-NI (pasirinkimas vykdomas paleidimo metu, skalarinis atsarginis variantas suderinamas su procesoriais, neturint aparatinės įrangos instrukcijų); Wasm tikslams įgalintas SIMD128 VPERM AES, Wasm-GC ir JS tikslams naudojamas nulinio krūvos paskirstymo T-Table AES. Teikiami įvairaus pločio santraukos, `Hasher` didėjančiojo maišymo funkcija ir `Stream` raktų srauto skaitytuvas, palaikantis `seek` / `fork`.

## Naudojimo pavyzdžiai

Įtraukite į `moon.pkg`:

```moonbit
import {
  "anydb/api/ihash",
}
```

Apskaičiuoti įvairaus pločio santraukas, didėjančiojo įrašymo ir deterministinių raktų srautų derivaciją:

```moonbit
// Apskaičiuoti 64 ir 256 bitų santraukas vienu metu
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// Didėjančiojo srauto įrašymas įvairius skaliarius ir baitų pjūvius
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// Sukurti raktų srautą, kuriame galima atsitiktinai pozicionuoti (seek) ir šakoti (fork)
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## Sąsajų aprašymas

### Santraukų skaičiavimas

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: priima nulinio kopijavimo `BytesView` ir neprivalomai nurodytą `seed`, apskaičiuoja skirtingo pločio mažojo pabaigos formato santraukas
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: nulinio kopijavimo santraukų sąsajos, skirtos `FixedArray[Byte]`

### Didėjančiojo įrašymo ir srautinių raktų

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## Našumo vertinimas

${ ./bench.md }

Vertinimo šaltinio kodą ir grafikų kūrimo scenarijų rasite [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench).
