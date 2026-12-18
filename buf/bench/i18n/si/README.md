# buf/bench

ඉහළ කාර්යසාධන බයිට් බුෆර් සහ ශූන්‍ය-පිටපත් ස්කෑනින් පදනම් කට්ටලයකි; [buf](https://github.com/anydb-run/api/tree/main/buf)（`ByteBuf` සහ `ReadBuf`）ප්‍රමිත පුස්තකාලයේ `@buffer.Buffer`, `BytesView` සහ ස්කේලර් විශ්ලේෂණ ක්‍රියාන්විත සමඟ සංසන්දනය කරයි。

## ක්‍රියාත්මක කිරීමේ ක්‍රමය

Native හෝ Wasm-GC යටතේ release පදනම් පරීක්ෂණය ක්‍රියාත්මක කරන්න:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

පදනම් පරීක්ෂණ ස්ක්‍රිප්ටය මඟින් ක්‍රියාත්මක කර සංසන්දන චිත්‍රලේඛ හෝ උණුසුම්-ලක්ෂ්‍ය විශ්ලේෂණ ප්‍රකාශයට පත් කරන්න:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## ඇගයීම් විෂයයන්

- `push_u32_le_4k` / `push_u64_le_4k`：ලිට්ල්-එන්ඩියන් පිළිවෙළින් 32-බිටු සහ 64-බිටු අසලක්ෂිත පූර්ණ සංඛ්‍යා සමූහ වශයෙන් ලිවීම
- `push_bytes_64k` / `push_utf8_4k`：විශාල බයිට් ස්ලයිස් එක් කිරීම සහ ASCII/UTF-8 පාඨ කේතන-ලිවීම
- `frame_mux_4k`：දිග පිරවීම（`patch_uint32_le`）සහිත බහු-ෆ්‍රේම් ද්විමය පැකට් බහුකරණ ලිවීම
- `find_byte_4k` / `find_crlf_4k`：`ReadBuf` මඟින් තනි බයිට්（`\n`）සහ පේළි විභේදක（`\r\n`）ඉහළ වේගයෙන් ස්කෑන් කිරීම
- `parse_i64_64x18`：`ReadBuf::parse_ascii_int64` මඟින් ASCII දශම පූර්ණ සංඛ්‍යා සමූහ වශයෙන් විශ්ලේෂණය කිරීම
