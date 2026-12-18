# ihash

Hitra knjižnica za haširanje, XOF in preskočljive ključne tokove, zasnovana na krožnih funkcijah AES in večplastnem drevesnem prepogibanju SIMD, katere vedenje je usklajeno s protokolom Rust [ihash](https://github.com/u220/ihash), pri čemer vsi ciljni zaledni sistemi proizvedejo bitno identičen izhod.

Cilji Native uporabljajo ARMv8 Crypto AES ter x86_64 AVX-512 VAES / AES-NI (izbira med izvajanjem, skalarne izvedbe pa zagotavljajo združljivost s procesorji brez strojne podpore), cilji Wasm omogočajo SIMD128 VPERM AES, cilji Wasm-GC in JS pa izvajajo T-Table AES brez alokacij na kupu; ponujajo povzetke različnih širin, inkrementalno haširanje prek `Hasher` ter ključne tokove `Stream`, ki podpirajo `seek` / `fork`.

## Primer uporabe

Uvozite v `moon.pkg`:

```moonbit
import {
  "anydb/api/ihash",
}
```

Izračunajte povzetke različnih širin, inkrementalno zapisujte podatke in izpeljite deterministične ključne tokove:

```moonbit
// Enkratni izračun povzetkov širin 64 in 256 bitov
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// Inkrementalno pretakanje različnih skalarjev in rezov bajtov
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// Ustvarjanje ključnega toka, ki omogoča naključno določanje položaja (seek) in vejitev (fork)
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## Opis vmesnikov

### Izračun povzetkov

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: sprejmejo `BytesView` brez kopiranja in po želji `seed`, nato pa izračunajo povzetke različnih širin v little-endian formatu
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: vmesnika za povzetke brez kopiranja, namenjena tipu `FixedArray[Byte]`

### Inkrementalni zapis in pretakani ključi

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## Meritve zmogljivosti

${ ./bench.md }

Viri meritev in skripte za ustvarjanje grafik najdete v [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench).
