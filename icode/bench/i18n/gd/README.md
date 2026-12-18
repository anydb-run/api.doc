# icode/bench

Kit deuchainn-beanch sèirealaichte MoonBit, a' dèanamh coimeas eadar `icode`, `moonbitlang/protobuf` is a' leabharlann àbhaisteach `@json` airson coileanadh is meud air an aon chruach dàta.

## Cruachan dàta deuchainn

- `log`: 10 mìle aonadan logaisteachd ruigsinneachd structaraichte
- `mesh`: 25 mìle grìogag chabhach 3D de mhullachan triantain
- `minecraft_savedata`: 500 sàbhalaidhean cluicheadair le snàgadh domhainn
- `mk48`: 1 mìle frèam ùrachaidh fìor-ùine eintiteasan is tìrr-shuidhe

## Rith an tomhas

Ruitheadh beanchmarkaidh release fo Native is Wasm-GC fa leth:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

Ruitheadh dearbhadh cearcall-latha gach còdadh is dì-chòdadh, còmhla ri deuchainnean smùide `@bench`:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## Mion-sgrùdadh coileanaidh is gineadh chlàran-grafa

Cruinnich sampallan teth bho Native Time Profiler (macOS `xctrace`):

```bash
moon run --release --target native --profile icode/bench
```

Reic co-dhiubh eadar-mheadhanach teacsa Wasm-GC (WAT) airson mion-sgrùdadh air inlining is sgrùdadh crìochnaich:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

Mìnich an clàr-grafa SVG a tha a' coimeas na trì leabharlannan gu h-ionadail no luchdaich suas e, agus ùraich an sgrìobhainn tomhas:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
