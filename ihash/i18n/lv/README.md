# ihash

Augstas veiktspējas haša, XOF un ar pāreju atbalstīta atslēgu plūsmas bibliotēka, kura balstīta uz AES kārtu funkcijām un daudzlīmeņu SIMD koka reducēšanu; darbība atbilst Rust [ihash](https://github.com/u220/ihash) protokolam, un visu aizmugures mērķplatformu iznākuma biti ir identiski.

Vietējām (Native) platformām tiek izmantoti ARMv8 Crypto AES un x86_64 AVX-512 VAES / AES-NI (izvēle tiek veikta izpildlaikā, skalarā atzarojumā nodrošināta saderība ar procesoriem bez aparatūras instrukcijām), Wasm platformai aktivizēts SIMD128 VPERM AES, savukārt Wasm-GC un JS platformās darbojas T-Table AES bez kaudzes piesaistes; tiek nodrošināti dažāda bitu platuma kopsaukumi, `Hasher` inkrementālā haša un `Stream` atslēgu plūsmas lasītājs, kas atbalsta `seek` / `fork`.

## Lietošanas piemērs

Iekļaujiet `moon.pkg`:

```moonbit
import {
  "anydb/api/ihash",
}
```

Aprēķiniet dažāda bitu platuma kopsaukumus, veiciet inkrementālu rakstīšanu un izvediet deterministisku atslēgu plūsmu:

```moonbit
// Vienā darbā aprēķina 64 bitu un 256 bitu kopsaukumus
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// Inkrementāli plūsmā ieraksta dažādus skāļus un baitu šķēlumus
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// Izveido atslēgu plūsmu, kurā iespējams nejauši pāriet (seek) un veikt atzarojumu (fork)
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## Saskarnes apraksts

### Kopsaukumu aprēķināšana

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: pieņem `BytesView` bez datu kopēšanas un pēc izvēles norāda `seed`, aprēķinot dažāda platuma mazābites kopsaukumus
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: `FixedArray[Byte]` orientēta kopsaukumu aprēķināšanas saskarne bez datu kopēšanas

### Inkrementāls ieraksts un plūsmas atslēgas

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## Veiktspējas novērtējums

${ ./bench.md }

Novērtējuma avotkodu un grafiku veidošanas skriptus skatiet [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench).
