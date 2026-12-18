# icode/bench

Isang suite ng benchmark sa serialization ng MoonBit na naghahambing ng performance at laki ng `icode`, `moonbitlang/protobuf`, at standard library na `@json` gamit ang iisang batch ng dataset.

## Dataset para sa pagsubok

- `log`：10,000 structured access log
- `mesh`：25,000 3D triangle vertex mesh
- `minecraft_savedata`：500 player save file na may malalim na nesting
- `mk48`：1,000 real-time entity at terrain update frame

## Pagsasagawa ng pagsusuri

Patakbuhin ang release benchmark sa bawat isa sa Native at Wasm-GC：

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

Patakbuhin ang lahat ng round-trip validation sa encoding/decoding at ang `@bench` smoke test：

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## Pagsusuri sa performance at pagbuo ng chart

Kolektahin ang mga hot-spot sample mula sa Native Time Profiler（macOS `xctrace`）：

```bash
moon run --release --target native --profile icode/bench
```

I-export ang text intermediate code（WAT）ng Wasm-GC para suriin ang inlining at boundary check：

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

Preview nang lokal o i-upload ang SVG chart na naghahambing sa tatlong library, at i-update ang dokumento ng pagsusuri：

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
