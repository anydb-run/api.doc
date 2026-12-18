# buf/bench

Errendimendu handiko byte-buferrak eta zero-kopia eskaneatzeko benchmark sorta; [buf](https://github.com/anydb-run/api/tree/main/buf)（`ByteBuf` eta `ReadBuf`）liburutegi estandarreko `@buffer.Buffer`, `BytesView` eta eskalarren deskonposaketa-inplementazioekin alderatzen ditu.

## Exekuzio-modua

Exekutatu release benchmarka Native edo Wasm-GC moduan:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

Exekutatu benchmark scriptaren bidez, eta sortu alderaketa-grafikoak edo hot-spoten profila:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## Ebaluazio-probak

- `push_u32_le_4k` / `push_u64_le_4k`：little-endian ordenan 32 eta 64 biteko sinaturik gabeko zenbaki osoak multzoka idaztea
- `push_bytes_64k` / `push_utf8_4k`：byte-zati handiak erantsi eta ASCII/UTF-8 kateak kodekatuta idaztea
- `frame_mux_4k`：luzera atzera betea (`patch_uint32_le`) duen marko anitzeko pakete binarioen multiplexazio-idazketa
- `find_byte_4k` / `find_crlf_4k`：`ReadBuf`-en byte bakarreko (`\n`) eta lerro-berriko (`\r\n`) eskaneamendu azkarra
- `parse_i64_64x18`：`ReadBuf::parse_ascii_int64` bidez ASCIIko hamartarren zenbaki osoak multzoka deskonposatzea
