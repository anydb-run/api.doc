# ihash

AES-en txandaketa-funtzioetan eta geruza anitzeko SIMD zuhaitz-errenkaetan oinarritutako abiadura handiko hash, XOF eta jauzi-ahalmeneko giltza-fluxuen libreria; portaera Rust-eko [ihash](https://github.com/u220/ihash) protokoloarekin bat dator, eta atzealde bakoitzaren irteerak bit bera ematen du.

Native helburuek ARMv8 Crypto AES eta x86_64 AVX-512 VAES / AES-NI erabiltzen dituzte (betearrian banatzen da; prozesadoreak hardware-instrukziorik ez badu, eskalar atzerakada erabiltzen da); Wasm helburuek SIMD128 VPERM AES aktibatzen dute; Wasm-GC eta JS helburuek, berriz, pileko esleipenik gabeko T-Table AES exekutatzen dute, zabalera anitzeko laburpenak, `Hasher` hash inkrementala eta `seek` / `fork` onartzen dituen `Stream` giltza-fluxu irakurgailua eskaintzen dituzte.

## Erabilera-adibideak

`moon.pkg`-n sartu:

```moonbit
import {
  "anydb/api/ihash",
}
```

Kalkulatu zabalera-bit anitzeko laburpenak, idatzi inkrementalki eta sortu giltza-fluxu deterministak:

```moonbit
// Alde bakarrean 64 bit eta 256 bit-eko laburpenak kalkulatu
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// Idatzi inkrementalki eta fluxu moduan eskalar anitzak eta byte-tarteak
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// Sortu ausaz kokatzeko (seek) eta adarkatzeko (fork) aukera duten giltza-fluxua
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## Interfazeen deskribapena

### Laburpenen kalkulua

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: kopia gabeko `BytesView` hartzen dute, eta aukeran `seed` zehazten da; zabalera desberdinetako little-endian laburpenak kalkulatzen dira
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: `FixedArray[Byte]`-rentzako kopia gabeko laburpen-interfazeak

### Idazketa inkrementala eta giltza-fluxuak

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## Errendimendu-balorazioa

${ ./bench.md }

Balorazioaren iturri-kodea eta irudizketa-eskriptua [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench) helbidean daude.
