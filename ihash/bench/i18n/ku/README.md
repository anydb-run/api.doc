# ihash/bench

Kîtê standardê ji bo pîvandina hêza hêşkirina bilez a ne-krîptografîk û hilberîna herikîna mifteyan; berfirehiya xebatê ya [ihash](https://github.com/anydb-run/api/tree/main/ihash) bi `Hasher` a pirtûkxaneya standard a MoonBit û pêkanîna referansê ya Rust re berawird bike.

## Awayê xebitandinê

Di bin Native an Wasm-GC de benchmarka release bixebitîne:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Koma kontrolê ya Rust û nirxandina berfireh a MoonBit a li ser armancên cuda bixebitîne:

```bash
bun ./ihash/bench/script/run.js
```

Nexşeyên SVG yên berawirdkirinê pêşdîtin an çêbike, û profîlkirina performansê bixebitîne:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## Pêvajoyên nirxandinê

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: Berawirdkirina berfirehiya xebatê ya xulasên `@ihash.hash64` û `Hasher` a pirtûkxaneya standard di dirêjahiyên cuda yên byteên têketinê de
- `stream_1m`: Berfirehiya xebatê ya `@ihash.Stream::fill` di hilberîna berdewam a 1 MiB herikîna mifteyên sexte-rastîn de
