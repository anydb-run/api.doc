# ihash/bench

Suitë benchmark-esh për hashe jo-kriptografike me shpejtësi të lartë dhe gjenerim rrjedhe çelësh, që krahason prodhimtarinë e [ihash](https://github.com/anydb-run/api/tree/main/ihash) me atë të `Hasher`-it të bibliotekës standarde të MoonBit dhe të implementimit referues të Rust.

## Mënyra e ekzekutimit

Ekzekuto benchmark-un e release-it në Native ose Wasm-GC:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Ekzekuto grupin kontrollues të Rust dhe vlerësimin e përgjithshëm të MoonBit përmes objektivave:

```bash
bun ./ihash/bench/script/run.js
```

Pashiko ose gjenero grafikun krahasues SVG dhe ekzekuto analizën e performancës:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## Projektet e vlerësimit

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: krahasimi i prodhimtarisë së përmbledhjeve midis `@ihash.hash64` dhe `Hasher`-it të bibliotekës standarde për gjatësi të ndryshme byte-esh të hyrjes
- `stream_1m`: prodhimtaria e `@ihash.Stream::fill` gjatë gjenerimit të vazhdueshëm të 1 MiB rrjedhe çelësh pseudorastësorë
