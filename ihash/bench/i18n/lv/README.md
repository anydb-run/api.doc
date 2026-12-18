# ihash/bench

Ne-kriptogrāfisko augstā ātruma hēša un atslēgu plūsmas ģenerēšanas pamatlikmju komplekts, kas salīdzina [ihash](https://github.com/anydb-run/api/tree/main/ihash), MoonBit standarta bibliotēkas `Hasher` un Rust referenču implementācijas caurlaides jaudu.

## Darbības veids

Palaidiet release pamatlikmi Native vai Wasm-GC vidē:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Palaidiet Rust salīdzinājuma grupu un MoonBit visaptverošo novērtējumu visiem mērķu platformām:

```bash
bun ./ihash/bench/script/run.js
```

Apskatiet vai ģenerējiet salīdzinājuma SVG diagrammu un palaidiet veiktspējas profilēšanu:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## Novērtējamie punkti

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: `@ihash.hash64` un standarta bibliotēkas `Hasher` hēša caurlaides jaudas salīdzinājums pie dažādiem ievades baitu garumiem
- `stream_1m`: `@ihash.Stream::fill` caurlaides jauda, nepārtraukti ģenerējot 1 MiB pseidogadījuma atslēgu plūsmu
