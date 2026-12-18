# blake3

BLAKE3 ක්‍රිප්ටෝග්‍රැෆික් හැෂ් සහ කොටස්-පදනම් Merkle උප-වෘක්ෂ සත්‍යාපන පුස්තකාලයකි; අතුරුමුහුණත සහ හැසිරීම Rust [b3_tree](https://github.com/u220/b3_tree) ප්‍රමිතියට අනුකූලය.

එක් වරක් හැෂ්, ප්‍රවාහාත්මක වර්ධිත සාරාංශ, XOF ඕනෑම දිගේ ප්‍රසාරණ ප්‍රතිදාන, යතුරු-පණිවිඩ සත්‍යාපනය, සන්දර්භ යතුරු ව්‍යුත්පන්නය, සෑම කොටසකම උප-හැෂ් කැල්බැක් සහ ප්‍රවාහාත්මක කොටස්-විලේයනය (`Merger`) සඳහා සහාය දක්වයි; Native ඉලක්ක සඳහා ARMv8 NEON සහ x86_64 AVX-512F+BW / AVX2 ක්‍රියාකාරී කාලීන ව්‍යාප්ති C විස්ත්‍රණ සක්‍රිය කරයි, Wasm ඉලක්ක සඳහා SIMD128 සමාන්තර සංකෝචනය සක්‍රිය කරයි, Wasm-GC සහ JS ඉලක්ක සඳහා ශුන්‍ය-ඇලෝකේෂන් අදිශ පථ ක්‍රියාන්විතයක් භාවිතා කරයි.

## භාවිත නිදර්ශන

`moon.pkg` තුළ ඇතුළත් කරන්න:

```moonbit
import {
  "anydb/api/blake3",
}
```

සම්මත සාරාංශ, යතුරු-හැෂ් සහ කොටස්-පාදක වර්ධිත විලේයනය ගණනය කිරීම:

```moonbit
// ප්‍රමිත එක්-වර හැෂ් කිරීම සහ ස්ලයිස් හැෂ් කිරීම
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// යතුරු සන්නාහ සහ සන්දර්භ යතුරු ව්‍යුත්පන්න කිරීම
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// සෑම කොටසකම උප-හැෂ් එක් වරක් ප්‍රතිදානය කරයි; විරාමයෙන් පසු දිගට කරගෙන යාම සහ කොටස්
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// විස්ථාපනයේදී තනි දත්ත කුටියක උප-හැෂ් එක වෙනම ගණනය කර, පසුව ක්‍රමානුකූලව ඒකාබද්ධ කර මූල හැෂ් එක ප්‍රතිස්ථාපනය කරයි
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

ධාරානිරන්තර වැඩිවීම් හැෂ් කිරීම, කුටි-පිළිවෙළ උප-හැෂ් කැල්බැක් සහ ධාරානිරන්තර මූල ඒකාබද්ධ කිරීම：

```moonbit
// ප්‍රමිත ප්‍රවාහාත්මක ලේඛනය සහ ප්‍රසාරිත ප්‍රතිදානය (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// ධාරානිරන්තර ලෙස ලිවීම සහ කුටි සීමා මත උප-හැෂ් කැල්බැක් ක්‍රියාත්මක කිරීම
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// ධාරානිරන්තර ඒකාබද්ධකය භාවිතයෙන් ක්‍රමානුකූලව උප-හැෂ් ඇතුළත් කර මූල හැෂ් එක ප්‍රතිස්ථාපනය කිරීම
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## අතුරුමුහුණත් පැහැදිලි කිරීම්

### මූලික සාරාංශ සහ යතුරු මෝඩ

- `empty_hash()`：හිස් ආදානයට අදාළ සම්මත BLAKE3 සංලක්ෂණය ආපසු ලබා දෙයි
- `hash(data)`：`BytesView` සඳහා සම්මත සංලක්ෂණය ගණනය කරයි
- `hash_xof(data, out_len)`: නියමිත බයිට් දිගක් සහිත ප්‍රසාරිත ප්‍රතිදාන සාරාංශයක් ජනනය කරයි
- `keyed_hash(key, data)`：යතුරක් භාවිතයෙන් BLAKE3-MAC ගණනය කරයි
- `derive_key(context, key_material)`：ක්ෂේත්‍ර-වෙන්කිරීමේ පසුබිම් පෙළ මත පදනම්ව යතුරක් ව්‍යුත්පන්න කරයි
- `hash_uint64_block(m0, ..., m15, block_len)`：පණිවිඩ රෙජිස්ටරවලට පටවූ තනි කුටියක් සඳහා ශුන්‍ය-වෙන්කිරීම සංකෝචනයක් ක්‍රියාත්මක කර කුඩා-අන්ත පළමු අංශක 64 ආපසු ලබා දෙයි

### කුටි-විභාජිත උප-වෘක්ෂ සහ සමාන්තර ඒකාබද්ධ කිරීම

- `hash_with(data, on_block, block_size?)`：2 හි ඝාත කුටි ප්‍රමාණ අනුව සංචාරය කර සෑම කුටියක් සඳහා `(offset, block_len, sub_hash)` ප්‍රතිදානය කර, මූල හැෂ
- `hash_blocks(data, block_size?)`：`(root_hash, block_hashes)` ටුපලය ආපසු ලබා දෙයි
- `part_hash(offset, is_only, data, block_size?)`：`offset` සමඟ පෙළගැස්වුණු ස්ථානයේ තනි බ්ලොක් දත්තවල උප-හැෂ් එක ස්වාධීනව ගණනය කරයි（සමස්ත දිග තනි බ්ලොක් එකකට සමාන හෝ ඊට අඩු විට `is_only = true` ලෙස සකසයි）
- `merge_root(hashes)`：පෙළගැස්වූ සෑම බ්ලොක් උප-හැෂ් එකක්ම එකවර ඒකාබද්ධ කර මූල සාරාංශය ආපසු ගොඩනගයි
- `Merger`：`Merger()`、`push(sub_hash)`、`finalize()`、`reset()`、`count()`、`is_empty()`，ප්‍රවාහාත්මකව උප-හැෂ් එක ක්‍රමයෙන් ඒකාබද්ධ කරයි

### ප්‍රවාහාත්මක ඉන්ක්‍රිමෙන්ටල් ගණනය කිරීම සහ නියතයන්

- `Hasher(block_size?)`、`Hasher::keyed(key, block_size?)`、`Hasher::derive_key(context, block_size?)`、`Hasher::with_callback(on_block, block_size?)`：විවිධ වර්ගයේ ප්‍රවාහාත්ම
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`：`BytesView` දත්ත අනුක්‍රමිකව එක් කිරීම, සාරාංශය උපුටා ගැනීම හෝ තත්ත්වය නැවත පිහිටුවීම
- `OUT_LEN`、`KEY_LEN`、`CHUNK_LEN`、`MIN_SIZE`：සම්මත දිග නියත
- `Blake3Error`：`InvalidBlockSize`、`InvalidOffset`、`InvalidLength`，`message()` ක්‍රමය සපයයි

## කාර්යසාධන ඇගයීම

${ ./bench.md }

ඇගයීම් මූලාශ්‍ර කේතය සහ රේඛාචිත්‍ර ස්ක්‍රිප්ට් [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench) හි බලන්න.
