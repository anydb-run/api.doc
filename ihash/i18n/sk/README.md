# ihash

Vysokorýchlostná knižnica pre hašovanie, XOF a preskočiteľné kľúčové prúdy založená na AES kolieskových funkciách a viacvrstvových stromových redukciách SIMD. Správanie je v súlade s protokolom Rust [ihash](https://github.com/u220/ihash), všetky backendové ciele poskytujú konzistentné bitové výstupy.

Natívne ciele využívajú ARMv8 Crypto AES a x86_64 AVX-512 VAES / AES-NI (distribúcia počas behu, skalárne zálohovanie kompatibilné s procesormi bez hardvérových inštrukcií). Ciele Wasm aktivujú SIMD128 VPERM AES, ciele Wasm-GC a JS spúšťajú T-Table AES bez alokácie na kope. K dispozícii sú súhrny viacerých šírok, inkrementálne hašovanie cez `Hasher` a čítačky kľúčových prúdov `Stream` podporujúce `seek` / `fork`.

## Príklad použitia

Importujte do `moon.pkg`:

```moonbit
import {
  "anydb/api/ihash",
}
```

Vypočítajte súhrny rôznych bitových šírok, inkrementálne zapisujte a odvodené deterministické kľúčové prúdy:

```moonbit
// Jednorazovo vypočítajte 64-bitový a 256-bitový súhrn
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// Inkrementálne zapisujte do prúdu rôzne skalárne hodnoty a rezy bajtov
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// Vytvorte kľúčový prúd s náhodným prístupom (seek) a vetvením (fork)
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## Popis rozhraní

### Výpočet súhrnov

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: prijímajú `BytesView` bez kopírovania a voliteľne `seed`, vypočítavajú súhrny rôznych šírok v malom-end formáte
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: rozhrania na výpočet súhrnov bez kopírovania pre `FixedArray[Byte]`

### Inkrementálny zápis a prúdové kľúče

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## Hodnotenie výkonu

${ ./bench.md }

Zdrojový kód na hodnotenie a skripty na vytvorenie grafov nájdete v [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench).
