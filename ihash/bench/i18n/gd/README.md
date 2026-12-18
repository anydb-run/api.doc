# ihash/bench

Suidheachadh benchmark airson hasachadh luath neo-chript-eòlach is gineadh sruthan iuchrach, a' dèanamh coimeas toraidh eadar [ihash](https://github.com/anydb-run/api/tree/main/ihash), `Hasher` ann an leabharlann stannardach MoonBit, is coileanadh iomraidh Rust.

## Dòigh ruith

Ruig an benchmark release fo Native no Wasm-GC：

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Ruig an t-sreath smachd Rust is deuchainn choileanaidh ioma-amasach MoonBit：

```bash
bun ./ihash/bench/script/run.js
```

Seall no gin chlàran coimeas SVG, is ruit anailis coileanaidh：

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## Pròiseactan deuchainn

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`：coimeas toraidh eadar `@ihash.hash64` is `Hasher` ann an leabharlann stannardach aig diofar fhaidh bhitean inntrigidh
- `stream_1m`：toradh `@ihash.Stream::fill` a' gineadh 1 MiB de shruth iuchrach mì-ghnàthach gu leantainneach
