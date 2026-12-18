# ihash

AES-i ringfunktsioonidele ja mitmekihilisele SIMD-puuvormingulisele kokkujagajale põhinev kiire hašimise-, XOF-i ja hüppatava võtmevoo teek, mille käitumine vastab Rust-i [ihash](https://github.com/u220/ihash) protokollile ning mille kõigi tagaotsa sihtmärkide väljundid on bititi identsed.

Kohaliku sihtmärgi puhul kasutatakse ARMv8 Crypto AES-i ja x86_64 AVX-512 VAES-i / AES-NI-d (käivitamisaegne jaotus, skalaarne tagasipöördumine ühildub protsessoritega ilma riistvara-instruktsioonideta), Wasm-i sihtmärgil on lubatud SIMD128 VPERM AES, Wasm-GC- ja JS-sihtmärkidel töötab null-heap-jaotusega T-Table AES; pakub mitme laiusega kokkuvõtteid, `Hasher`-i järkjärgulist hašimist ning `seek`-i ja `fork`-i toetavat `Stream`-i võtmevoo lugejat.

## Kasutusnäide

Importi `moon.pkg`-sse:

```moonbit
import {
  "anydb/api/ihash",
}
```

Arvuta mitmesuguse bitilaiusega kokkuvõtteid, kirjuta järkjärgult voogu ning tuletage deterministlikku võtmevoolu:

```moonbit
// Arvuta ühe korraga 64-bitine ja 256-bitine kokkuvõte
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// Kirjuta järkjärgult voogu mitmesuguseid skaale ja baatide lõike
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// Loo võtmevool, mille juurde saab juhuslikult positsioneerida (seek) ja millest saab luua haru (fork)
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## Liidese kirjeldus

### Kokkuvõtte arvutamine

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: võtavad vastu null-kopeerimisega `BytesView`-i ja valikulise `seed`-i ning arvutavad erineva laiusega väike-endian-kokkuvõtteid
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: `FixedArray[Byte]`-i jaoks mõeldud null-kopeerimisega kokkuvõtte liides

### Järkjärguline kirjutamine ja vooguv võti

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## Tootlikkuse hindamine

${ ./bench.md }

Hindamise lähtekood ja graafikute genereerimise skriptid asuvad aadressil [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench).
