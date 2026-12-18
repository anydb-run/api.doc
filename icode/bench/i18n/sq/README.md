# icode/bench

Suited e testeve referencë për serializimin në MoonBit, e cila krahason performancën dhe madhësinë e `icode`, `moonbitlang/protobuf` dhe bibliotekës standarde `@json` mbi të njëjtin grup të dhënash.

## Grupi i të dhënave për testim

- `log`: 10 000 regjistra të strukturuar të qasjes
- `mesh`: rrjetë me 25 000 kulme trekëndëshash 3D
- `minecraft_savedata`: 500 arkiva lojtarësh me ndërthurje të thellë
- `mk48`: 1 000 kuadra përditësimi në kohë reale të entiteteve dhe terrenit

## Ekzekutimi i vlerësimit

Ekzekutoje teste referencë në modalitetin release, veçmas në Native dhe Wasm-GC:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

Ekzekutoje të gjithë verifikimin e përsëritur të kodimit/dekodimit dhe testeve të shpejtë `@bench`:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## Analiza e performancës dhe gjenerimi i grafikëve

Merr mostrat e pikave nxehtë nga Native Time Profiler (macOS `xctrace`):

```bash
moon run --release --target native --profile icode/bench
```

Eksportoj kodin ndërmjetës tekstual të Wasm-GC (WAT) për analizimin e inlajmimit dhe kontrollit të kufijve:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

Shiko lokalisht ose ngarko grafikun SVG me krahasimin e tri bibliotekave dhe përditëso dokumentin e vlerësimit:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
