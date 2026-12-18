# ihash/bench

රහස්‍ය නොවන ඉක්මන් හැෂ් සහ යතුරු ප්‍රවාහ ජනන සඳහා පදනම් කට්ටලයක්; [ihash](https://github.com/anydb-run/api/tree/main/ihash) සහ MoonBit ප්‍රමිති පොතේ `Hasher` සහ Rust යොමු ක්‍රියාත්මකය අතර කාර්යසාධන සංසන්දනය කරයි.

## ක්‍රියාත්මක කිරීමේ ක්‍රමය

Native හෝ Wasm-GC යටතේ release පදනම් පරීක්ෂණය ක්‍රියාත්මක කරන්න:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Rust පාලන කණ්ඩායම සහ MoonBit ප්‍රති-ඉලක්ක සමස්ත ඇගයීම ක්‍රියාත්මක කරන්න:

```bash
bun ./ihash/bench/script/run.js
```

සංසන්දන SVG ප්‍රස්තාර පූර්වාපේක්ෂා කරන්න හෝ ජනනය කරන්න, සහ කාර්යසාධන විශ්ලේෂණය ක්‍රියාත්මක කරන්න:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## ඇගයීම් ව්‍යාපෘති

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: විවිධ ආදාන බයිට දිගවලදී `@ihash.hash64` සහ ප්‍රමිති පොතේ `Hasher` අතර සාරාංශ කාර්යසාධන සංසන්දනය
- `stream_1m`: `@ihash.Stream::fill` මඟින් අඛණ්ඩව 1 MiB ව්‍යාජ-අහඹු යතුරු ප්‍රවාහයක් ජනනය කිරීමේ කාර්යසාධනය
