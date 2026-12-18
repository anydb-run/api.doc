# ihash

AES રાઉન્ડ ફંક્શન અને બહુસ્તરીય SIMD ટ્રી-ફોલ્ડિંગ પર આધારિત ઉચ્ચ-ગતિ હેશિંગ, XOF અને જમ્પ-સક્ષમ કી-સ્ટ્રીમ લાઇબ્રેરી, Rust [ihash](https://github.com/u220/ihash) પ્રોટોકોલ સાથે વર્તનમાં સુસંગત, દરેક બેકએન્ડ લક્ષ્ય પર આઉટપુટ બિટ્સ સમાન.

Native લક્ષ્યો ARMv8 Crypto AES અને x86_64 AVX-512 VAES / AES-NI નો ઉપયોગ કરે છે (રનટાઇમ પર વિતરણ, સ્કેલર રીફોલ્ટ હાર્ડવેર-નિર્દેશ વિનાના પ્રોસેસર સાથે સુસંગત), Wasm લક્ષ્યો SIMD128 VPERM AES સક્ષમ કરે છે, અને Wasm-GC તથા JS લક્ષ્યો શૂન્ય-હીપ-એલોકેશન T-Table AES ચલાવે છે; વિવિધ-પહોળાઈના સારાંશો, `Hasher` ઇન્ક્રિમેન્ટલ હેશિંગ અને `seek` / `fork`ને સપોર્ટ કરતા `Stream` કી-સ્ટ્રીમ રીડર્સ પૂરા પાડે છે.

## ઉપયોગનું ઉદાહરણ

`moon.pkg`માં આમદ કરો:

```moonbit
import {
  "anydb/api/ihash",
}
```

વિવિધ બિટ-પહોળાઈના સારાંશોની ગણતરી કરો, ઇન્ક્રિમેન્ટલ લેખન કરો અને નિર્ધારિત કી-સ્ટ્રીમ તૈયાર કરો:

```moonbit
// એક જ વખતમાં 64-બિટ અને 256-બિટ સારાંશોની ગણતરી કરો
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// વિવિધ સ્કેલર્સ અને બાઇટ સ્લાઇસને ઇન્ક્રિમેન્ટલ સ્ટ્રીમમાં લખો
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// રેન્ડમલે પહોંચી શકાય તેવા (seek) અને શાખાબદ્ધ (fork) કરી શકાય તેવા કી-સ્ટ્રીમ બનાવો
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## ઇન્ટરફેસ વિવરણી

### સારાંશ ગણતરી

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: ઝીરો-કોપી `BytesView` સ્વીકારે છે અને વૈકલ્પિક રીતે `seed` નિર્દિષ્ટ કરી શકાય છે; વિવિધ પહોળાઈના લિટલ-એન્ડિયન સારાંશોની ગણતરી કરે છે
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: `FixedArray[Byte]` માટેનું ઝીરો-કોપી સારાંશ ઇન્ટરફેસ

### ઇન્ક્રિમેન્ટલ લેખન અને સ્ટ્રીમિંગ કી

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## પ્રદર્શન મૂલ્યાંકન

${ ./bench.md }

મૂલ્યાંકનનો સોર્સ કોડ અને ચાર્ટ તૈયાર કરવાની સ્ક્રિપ્ટ [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench)માં જુઓ.
