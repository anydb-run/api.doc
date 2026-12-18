# ihash/bench

Set safonau ar gyfer hashio cyflym heb ddiogelwch cryptograffig a chynhyrchu llif allweddi, gan gymharu trwythiant [ihash](https://github.com/anydb-run/api/tree/main/ihash) â `Hasher` llyfrgell safonol MoonBit a gweithrediad cyfeiriadol Rust.

## Ffordd o redeg

Rhedeg y safonau rhyddhau dan Native neu Wasm-GC：

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Rhedeg y grŵp cymharol Rust a'r asesiad cyffredinol traws-darged MoonBit：

```bash
bun ./ihash/bench/script/run.js
```

Rhagolwg neu gynhyrchu diagramau cymharol SVG, a rhedeg dadansoddiad perfformiad：

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## Prosiectau asesiad

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: cymhariaeth trwythiant crynodeb rhwng `@ihash.hash64` a `Hasher` llyfrgell safonol ar hydau bytedd mewnbwn gwahanol
- `stream_1m`: trwythiant `@ihash.Stream::fill` wrth gynhyrchu 1 MiB o lif allweddi ffug-arhap yn barhaus
