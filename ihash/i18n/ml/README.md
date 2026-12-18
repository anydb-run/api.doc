# ihash

AES റൗണ്ട് ഫംഗ്ഷനുകളും ബഹുപടല SIMD ട്രീ ഫോൾഡിങ്ങും അടിസ്ഥാനമാക്കിയുള്ള ഉയർന്ന വേഗതയുള്ള ഹാഷ്, XOF, ജംപ് ചെയ്യാവുന്ന കീസ്‌ട്രീം ലൈബ്രറി; പെരുമാറ്റം Rust [ihash](https://github.com/u220/ihash) പ്രോട്ടോകോളുമായി പൊരുത്തപ്പെടുന്നു, എല്ലാ ബാക്ക്എൻഡ് ലക്ഷ്യങ്ങളിലും ഔട്ട്പുട്ട് ബിറ്റുകൾ ഒന്നുതന്നെ.

Native ലക്ഷ്യങ്ങൾ ARMv8 Crypto AES, x86_64 AVX-512 VAES / AES-NI ഉപയോഗിക്കുന്നു (റൺടൈം ഡിസ്പാച്ച്; ഹാർഡ്‌വെയർ നിർദ്ദേശങ്ങളില്ലാത്ത പ്രോസസ്സറുകളിൽ സ്കെയ്ലർ ഫോൾബാക്ക്), Wasm ലക്ഷ്യങ്ങൾ SIMD128 VPERM AES പ്രവർത്തനക്ഷമമാക്കുന്നു, Wasm-GC, JS ലക്ഷ്യങ്ങൾ സീറോ-ഹീപ്പ്-അലോക്കേഷൻ T-Table AES പ്രവർത്തിപ്പിക്കുന്നു; ബഹു-വീതി ഡൈജസ്റ്റുകൾ, `Hasher` ഇൻക്രിമെന്റൽ ഹാഷിംഗ്, `seek` / `fork` പിന്തുണയുള്ള `Stream` കീസ്‌ട്രീം റീഡർ നൽകുന്നു.

## ഉപയോഗ ഉദാഹരണം

`moon.pkg`-ൽ ഇൻക്ലൂഡ് ചെയ്യുക:

```moonbit
import {
  "anydb/api/ihash",
}
```

വിവിധ ബിറ്റ്-വീതി ഡൈജസ്റ്റുകൾ കണക്കാക്കുക, ഇൻക്രിമെന്റൽ എഴുത്ത്, ഡിടർമിനിസ്റ്റിക് കീസ്‌ട്രീം ഡെറിവ് ചെയ്യുക:

```moonbit
// ഒറ്റയടിക്ക് 64-ബിറ്റ്, 256-ബിറ്റ് ഡൈജസ്റ്റുകൾ കണക്കാക്കുക
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// ഇൻക്രിമെന്റൽ സ്ട്രീമിംഗ് വഴി വിവിധ സ്കെയ്ലറുകൾ, ബൈറ്റ് സ്ലൈസുകൾ എഴുതുക
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// റാൻഡം ലൊക്കേഷൻ (seek) ചെയ്യാവുന്നതും ബാഗ് (fork) ചെയ്യാവുന്നതുമായ കീസ്‌ട്രീം സൃഷ്ടിക്കുക
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## ഇന്റർഫേസ് വിവരണം

### ഡൈജസ്റ്റ് കണക്കുകൂട്ടൽ

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: കോപ്പിയില്ലാത്ത `BytesView` സ്വീകരിക്കുകയും ഐച്ഛികമായി `seed` നിർദ്ദേശിക്കുകയും ചെയ്ത് വിവിധ വീതിയുള്ള ലിറ്റിൽ-എൻഡിയാൻ ഡൈജസ്റ്റുകൾ കണക്കാക്കുന്നു
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: `FixedArray[Byte]`-ക്കായുള്ള കോപ്പിയില്ലാത്ത ഡൈജസ്റ്റ് ഇന്റർഫേസുകൾ

### ഇൻക്രിമെന്റൽ എഴുത്തും സ്ട്രീമിംഗ് കീസ്

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## പ്രകടന മൂല്യനിർണ്ണയം

${ ./bench.md }

മൂല്യനിർണ്ണയ സോഴ്‌സ് കോഡും ചാർട്ടിംഗ് സ്ക്രിപ്റ്റുകളും [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench)-ൽ കാണുക.
