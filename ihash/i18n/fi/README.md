# ihash

AES-kiertotoimintoihin ja monikerroksiseen SIMD-puukasa-alennukseen perustuva nopea hashi-, XOF- ja hyppäyskelpoinen avainvirtakirjasto. Toiminta on linjassa Rustin [ihash](https://github.com/u220/ihash)-protokollan kanssa, ja kaikki takapääkohteet tuottavat bittitarkasti samat tulokset.

Natiivikohteessa käytetään ARMv8:n Crypto AES:ää ja x86_64:n AVX-512 VAES / AES-NI -ohjaustä (ajoaikaan perustuva jakelu, skaalattu palautus yhteensopiva prosessoreille ilman laitteisto-ohjaustä). Wasm-kohteessa on käytössä SIMD128 VPERM AES, Wasm-GC- ja JS-kohteissa nolla-heap-allokointia tukeva T-Table AES. Kirjasto tarjoaa useita tiivisteen leveyksiä, `Hasher`-luokan inkrementaalisen hashaustuksen sekä `seek` / `fork` -toimintoja tukevan `Stream`-avainvirran lukijan.

## Käyttöesimerkki

Tuonti `moon.pkg`-tiedostoon:

```moonbit
import {
  "anydb/api/ihash",
}
```

Tiivisteiden laskenta useilla bittilevyksillä, inkrementaalinen kirjoittaminen sekä deterministisen avainvirran derivointi:

```moonbit
// Laske kerralla 64- ja 256-bittiset tiivisteet
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// Kirjoita inkrementaalisesti virtaan erilaisia skalaareja ja tavusirkoja
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// Luo avainvirta, joka tukee satunnaista sijoittamista (seek) ja haarautumista (fork)
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## Rajapintaseloste

### Tiivisteen laskenta

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: ottavat vastaan nollakopiointia käyttävän `BytesView`-tietorakenteen ja valinnaisen `seed`-alkion sekä laskevat eri levyisiä little-endian-tiivisteitä
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: nollakopiointia käyttävät tiivysterapinnat `FixedArray[Byte]`-tietorakenteille

### Inkrementaalinen kirjoittaminen ja virtamuotoiset avaimet

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## Suorituskykyarvio

${ ./bench.md }

Arvioinnin lähdekoodi ja piirtoskripti löytyvät osoitteesta [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench).
