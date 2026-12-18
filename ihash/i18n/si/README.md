# ihash

AES රවුන්ඩ් ශ්‍රිත සහ බහු-ස්තර SIMD වෘක්ෂාකාර ෆෝල්ඩින් මූලික කර ගත් ඉහළ වේගයේ හැෂ්, XOF සහ සීඝ්‍ර පිහිටුවීමට හැකි යතුරු-ප්‍රවාහ පුස්තකාලයකි. Rust [ihash](https://github.com/u220/ihash) ප්‍රොටෝකෝලයට අනුකූල හැසිරීමක් ගනී, සෑම බැක්-එන්ඩ් ඉලක්කයකම ප්‍රතිදාන බිටුවන් සෘජුව ගනී.

Native ඉලක්ක සඳහා ARMv8 Crypto AES සහ x86_64 AVX-512 VAES / AES-NI භාවිතා කරයි (ප්‍රයෝග-වේලා ව්‍යාප්තිය, දෘශාංග නියම නොමැති ප්‍රශාසක සඳහා ස්කේලර් පිටුබැසීම සුරකින අතර), Wasm ඉලක්ක සඳහා SIMD128 VPERM AES සක්‍රීය කෙරේ, Wasm-GC සහ JS ඉලක්ක සඳහා ශූන්‍ය-කඳුකර T-Table AES ක්‍රියාත්මක වේ. බහු-පළල් සාරාංශ, `Hasher` ඉන්ක්‍රිමෙන්ටල් හැෂින් සහ `seek` / `fork` සඳහා සහාය දක්වන `Stream` යතුරු-ප්‍රවාහ කියවන්නෙක් සපයයි.

## භාවිතා උදාහරණ

`moon.pkg` තුළ ඇතුළත් කරන්න:

```moonbit
import {
  "anydb/api/ihash",
}
```

විවිධ බිටු පළල් සාරාංශ ගණනය කිරීම, ඉන්ක්‍රිමෙන්ටල් ලිවීම සහ නිර්දිෂ්ඨ යතුරු-ප්‍රවාහ ව්‍යුත්පන්න කිරීම:

```moonbit
// එකවර 64-බිටු සහ 256-බිටු සාරාංශ ගණනය කිරීම
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// විවිධ ස්කේලර් සහ බයිට් ස්ලයිස් ඉන්ක්‍රිමෙන්ටල් ප්‍රවාහ ලිවීම
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// අහඹු පිහිටුවීමට (seek) සහ ශාඛා කිරීමට (fork) හැකි යතුරු-ප්‍රවාහයක් නිර්මාණය කිරීම
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## අතුරුමුහුණත් විස්තර

### සාරාංශ ගණනය

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: කොපි නොකරන `BytesView` පිළිගෙන, විකල්පයක් ලෙස `seed` දැක්වීමෙන් විවිධ පළල්වල little-endian සාරාංශ ගණනය කරයි
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: `FixedArray[Byte]` සඳහා කොපි නොකරන සාරාංශ අතුරුමුහුණත්

### ඉන්ක්‍රිමෙන්ටල් ලිවීම සහ ප්‍රවාහ යතුරු

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## කාර්යසාධන ඇගයීම

${ ./bench.md }

ඇගයීමේ මූලාශ්‍ර කේතය සහ රේඛාචිත්‍ර ස්ක්‍රිප්ටය [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench) හි දැක්වේ.
