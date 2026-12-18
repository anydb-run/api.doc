# blake3/bench

BLAKE3 ක්‍රිප්ටෝග්‍රැෆික් හැෂිකරණ සහ ඛණ්ඩිත උප-වෘක්ෂ ඒකාබද්ධ කිරීමේ කාර්යසාධන මිනුම් කට්ටලයක්; ඉලක්ක පද්ධති හරහා ත්‍රාහිතාව මනිනු ලබා නිල Rust `blake3` සහ `b3_tree` සමඟ සංසන්දනාත්මකව ඇගයීම සිදු කරයි.

මූලික පුස්තකාලය [blake3](https://github.com/anydb-run/api/tree/main/blake3) හි පිහිටා ඇති අතර, සාමාන්‍ය මිනුම් මෙවලම [bench](https://github.com/anydb-run/api/tree/main/bench) හි දැක්වේ.

## ක්‍රියාත්මක කිරීමේ ක්‍රම

Native හෝ Wasm-GC යටතේ release මිනුම ක්‍රියාත්මක කරන්න (JSON දර්ශක ප්‍රකාශයට පත් කරයි):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Rust සංසන්දන කණ්ඩායම සහ MoonBit අතර-ඉලක්ක සමස්ත ඇගයීම ක්‍රියාත්මක කරන්න:

```bash
bun ./blake3/bench/script/run.js
```

ස්ථානීයව පූර්වාදර්ශනය කරන්න හෝ සංසන්දන SVG ප්‍රස්තාර ජනනය කරන්න, එමෙන්ම උණුසුම්-බින්දු නියැදිගැනීම සහ WAT විශ්ලේෂණය ක්‍රියාත්මක කරන්න:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## ඇගයීමේ විෂයයන්

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: විවිධ ආදාන ප්‍රමාණ යටතේ `@blake3.hash` හි තනි සාරාංශයක ත්‍රාහිතාව
- `hash_blocks_4m`: විශාල ඛණ්ඩ පැයලෝඩ් මත `@blake3.hash_blocks` සියලු උප-බ්ලොක් හැෂි ප්‍රකාශයට පත් කිරීමට ගතවන කාලය
- `merge_root`: උප-බ්ලොක් සාරාංශ අරාවකට Merkle වෘක්ෂ ඒකාබද්ධ කිරීම සිදු කිරීම සඳහා `@blake3.merge_root` ගතවන කාලය
