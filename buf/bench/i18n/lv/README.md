# buf/bench

Augstas veiktspējas baitu buferu un nulles kopēšanas skenēšanas salīdzinājuma komplekts, kurā [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` un `ReadBuf`) tiek salīdzināts ar standarta bibliotēku `@buffer.Buffer`, `BytesView` un skāļo vērtību parsēšanas implementācijām.

## Palaišanas veids

Native vai Wasm-GC režīmā palaidiet izlaidības (release) salīdzinājumus:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

Palaidiet ar salīdzinājuma skriptu, lai izvestu salīdzinājuma diagrammas vai identificētu noslogojumus:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## Testējamie rādītāji

- `push_u32_le_4k` / `push_u64_le_4k`: masveida mazā endiana 32 bitu un 64 bitu bezzīmju veselu skaitļu ierakstīšana
- `push_bytes_64k` / `push_utf8_4k`: liela baitu šķēluma pievienošana un ASCII/UTF-8 virkņu kodēšanas ierakstīšana
- `frame_mux_4k`: vairāku kadru bināro paketu ierakstīšana ar garuma aizpildīšanu (`patch_uint32_le`)
- `find_byte_4k` / `find_crlf_4k`: `ReadBuf` ātra viena baita (`\n`) un rindas zīmes (`\r\n`) skenēšana
- `parse_i64_64x18`: `ReadBuf::parse_ascii_int64` masveida ASCII desmitnieka veselu skaitļu parsēšana
