# blake3

BLAKE3 ക്രിപ്റ്റോഗ്രാഫിക് ഹാഷിങ്ങിനും ബ്ലോക്ക്-വൈസ് Merkle ഉപവൃക്ഷ സ്ഥിരീകരണത്തിനുമുള്ള ലൈബ്രറി; ഇന്റർഫേസും പെരുമാറ്റവും Rust-ലെ [b3_tree](https://github.com/u220/b3_tree) സ്പെസിഫിക്കേഷനുമായി പൊരുത്തപ്പെടുന്നു.

ഒറ്റ ഘട്ട ഹാഷിങ്, സ്ട്രീമിങ് ഇൻക്രിമെന്റൽ ഡൈജസ്റ്റ്, XOF ഏത് നീളത്തിലുമുള്ള വിപുലീകരണ ഔട്ട്പുട്ട്, കീ-ബേസ്ഡ് മെസേജ് ആഥന്റിക്കേഷൻ, കോൺടെക്സ്റ്റ്-ബേസ്ഡ് കീ ഡെറൈവേഷൻ, ഓരോ ബ്ലോക്കിന്റെയും ഉപഹാഷ് കോൾബാക്ക്, സ്ട്രീമിങ് ബ്ലോക്ക് മെർജ് (`Merger`) എന്നിവ പിന്തുണയ്ക്കുന്നു; Native ലക്ഷ്യങ്ങളിൽ ARMv8 NEON, x86_64 AVX-512F+BW / AVX2 സജ്ജീകരിച്ച് C വിപുലീകരണങ്ങൾ റൺടൈമിൽ വിതരണം ചെയ്യുന്നു; Wasm ലക്ഷ്യങ്ങളിൽ SIMD128 പാരലൽ കംപ്രഷൻ സജ്ജീകരിക്കുന്നു; Wasm-GC, JS ലക്ഷ്യങ്ങളിൽ ശൂന്യ-അലോകേഷൻ സ്കെയ്ലർ-റജിസ്റ്റർ നടപ്പീകരണം പ്രവർത്തിപ്പിക്കുന്നു.

## ഉപയോഗ ഉദാഹരണം

`moon.pkg`-ൽ ഇത് ഉൾപ്പെടുത്തുക:

```moonbit
import {
  "anydb/api/blake3",
}
```

സ്റ്റാൻഡേർഡ് ഡൈജസ്റ്റ്, കീ ഹാഷ്, ബ്ലോക്ക്-വൈസ് ഇൻക്രിമെന്റൽ മെർജ് എന്നിവ കണക്കാക്കുക:

```moonbit
// സ്റ്റാൻഡേർഡ് ഒറ്റതവണ ഹാഷിങ്ങും സ്ലൈസ് ഹാഷിങ്ങും
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// കീ അംഗീകാരവും കോൺടെക്സ്റ്റ് കീ ഡെറിവേഷനും
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// ഓരോ ബ്ലോക്കിന്റെയും ഉപഹാഷ് ഒറ്റയടിക്ക് ഔട്ട്പുട്ട് ചെയ്യുന്നു; ബ്രേക്ക്‌പോയിന്റ് റെസ്യൂമ്പ്, ബ്ലോക്ക് സ്ഥിരീകരണം എന്നിവയ്ക്കായി
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// ഒരു ഓഫ്‌സെറ്റിലെ ഒരു ഡാറ്റാ ബ്ലോക്കിന്റെ ഉപഹാഷ് സ്വതന്ത്രമായി കണക്കാക്കി, തുടർന്ന് ക്രമബദ്ധമായി മെർജ് ചെയ്ത് റൂട്ട് ഹാഷ് പുനഃസൃഷ്ടിക്കുന്നു
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

സ്ട്രീമിങ് ഇൻക്രിമെന്റൽ ഹാഷിങ്, ഓരോ ബ്ലോക്കിന്റെയും ഉപഹാഷ് കോൾബാക്ക്, സ്ട്രീമിങ് റൂട്ട് മെർജ്:

```moonbit
// സ്റ്റാൻഡേർഡ് സ്ട്രീം വൈറ്റിയും എക്സ്റ്റൻഡഡ് ഔട്ട്പുറും (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// സ്ട്രീമായി എഴുതുകയും ബ്ലോക്ക് അതിർത്തികളിൽ ഉപഹാഷ് കോൾബാക്കുകൾ പ്രവർത്തിപ്പിക്കുകയും ചെയ്യുന്നു
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// സ്ട്രീമിങ് മെർജർ ഉപയോഗിച്ച് ഉപഹാഷുകൾ ക്രമാനുസരണം പുഷ് ചെയ്ത് റൂട്ട് ഹാഷ് പുനഃസൃഷ്ടിക്കുന്നു
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## ഇന്റർഫേസ് വിശദീകരണം

### അടിസ്ഥാന സമ്മറിയും കീ മോഡുകളും

- `empty_hash()`: ശൂന്യ ഇൻപുട്ടിന് അനുരൂപമായ സ്റ്റാൻഡേർഡ് BLAKE3 ഡൈജസ്റ്റ് തിരികെ നൽകുന്നു
- `hash(data)`: `BytesView`-ന്റെ സ്റ്റാൻഡേർഡ് ഡൈജസ്റ്റ് കണക്കാക്കുന്നു
- `hash_xof(data, out_len)`: നിർദിഷ്ട ബൈറ്റ് ദൈർഘ്യമുള്ള എക്സ്റ്റൻസിബിൾ ഔട്ട്പുട്ട് സമ്മറി സൃഷ്ടിക്കുന്നു
- `keyed_hash(key, data)`: കീ ഉപയോഗിച്ച് BLAKE3-MAC കണക്കാക്കുന്നു
- `derive_key(context, key_material)`: ഡൊമെയ്ൻ-സെപ്പറേഷൻ കോൺടെക്സ്റ്റ് സ്ട്രിങ്ങിനെ അടിസ്ഥാനമാക്കി കീ ഡെറൈവ് ചെയ്യുന്നു
- `hash_uint64_block(m0, ..., m15, block_len)`: മെസേജ് റജിസ്റ്ററുകളിൽ നിറച്ച ഒരു ബ്ലോക്കിൽ ശൂന്യ-അലോകേഷൻ കംപ്രഷൻ നടത്തി ലിറ്റിൽ-എൻഡിയൻ ക്രമത്തിലുള്ള ആദ്യ 64-ബിറ്റ് പൂർണ്ണസംഖ്യ തിരികെ നൽകുന്നു

### ബ്ലോക്ക് ഉപവൃക്ഷങ്ങളും പാരലൽ മെർജും

- `hash_with(data, on_block, block_size?)`: 2-ന്റെ ഘാതമായ ബ്ലോക്ക് വലുപ്പം ഉപയോഗിച്ച് ഓരോ ബ്ലോക്കും സഞ്ചരിച്ച് `(offset, block_len, sub_hash)` ഔട്ട്പുട്ട് ചെയ്ത് റൂട്ട് ഹാഷ് തിരികെ നൽകുന്നു
- `hash_blocks(data, block_size?)`: `(root_hash, block_hashes)` ട്യൂപ്പിൾ തിരികെ നൽകുന്നു
- `part_hash(offset, is_only, data, block_size?)`: `offset`-ൽ അലൈൻ ചെയ്ത ഒരു ബ്ലോക്ക് ഡാറ്റയുടെ ഉപഹാഷ് സ്വതന്ത്രമായി കണക്കാക്കുന്നു (ആകെ നീളം ഒരു ബ്ലോക്കിനേക്കാൾ കൂടുതലല്ലെങ്കിൽ `is_only = true` ആക്കുക)
- `merge_root(hashes)`: ക്രമബദ്ധമായ ഓരോ ബ്ലോക്കിന്റെയും ഉപഹാഷുകൾ ഒറ്റയടിക്ക് മെർജ് ചെയ്ത് റൂട്ട് ഡൈജസ്റ്റ് പുനഃസൃഷ്ടിക്കുന്നു
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()` എന്നിവ ഉപയോഗിച്ച് ഉപഹാഷുകൾ സ്ട്രീമായി ഇൻക്രിമെന്റൽ മെർജ് ചെയ്യുന്നു

### സ്ട്രീം അധിഷ്ഠിത ഇൻക്രിമെന്റൽ കണക്കുകൂട്ടലും സ്ഥിരാങ്കങ്ങളും

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)` എന്നിവ വിവിധ തരത്തിലുള്ള സ്ട്രീമിങ് ഹാഷർകൾ നിർമ്മിക്കുന്നു
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()` എന്നിവ `BytesView` ഡാറ്റ ഇൻക്രിമെന്റൽമായി ചേർക്കുകയോ ഡൈജസ്റ്റ് എടുക്കുകയോ സ്റ്റേറ്റ് റീസെറ്റ് ചെയ്യുകയോ ചെയ്യുന്നു
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: സ്റ്റാൻഡേർഡ് നീള കോൺസ്റ്റന്റുകൾ
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength` എന്നിവയും `message()` മെത്തഡും നൽകുന്നു

## പ്രകടന വിലയിരുത്തൽ

${ ./bench.md }

ബെൻച്മാർക്ക് സോഴ്‌സ് കോഡും പ്ലോട്ടിംഗ് സ്ക്രിപ്റ്റുകളും [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench)-ൽ കാണുക.
