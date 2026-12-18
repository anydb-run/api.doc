# icode/bench

Kîtê testên benchmarkê yên serialîzasyona MoonBit; di bin heman komploya daneyan de performans û mezinahiya `icode`、`moonbitlang/protobuf` û pirtûkxaneya standard `@json` berawird dike.

## Komploya daneyên testê

- `log`：10 hezar tomarkiriyên aksesê yên avahîdar
- `mesh`：25 hezar torên sêgoşeyên 3D yên xalên serê
- `minecraft_savedata`：500 depokiriyên lîstikvanan ên kûr-avahîdar
- `mk48`：1 hezar çarçoveyên nûvekirina rastdem a entîteyan û erdê

## Rêxistina nirxandinê

Di Native û Wasm-GC de bi rêzê benchmarka releaseê bimeşînin:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

Hemû kontrolên vegerandina kodkirin û vekodandinê û testên smoke yên `@bench` bimeşînin:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## Analîza performansê û çêkirina grafîkan

Nimûneyên germ ên Native Time Profiler berhev bikin (macOS `xctrace`):

```bash
moon run --release --target native --profile icode/bench
```

Koda navîn a nivîskî ya Wasm-GC (WAT) derxin da ku inlinekirin û kontrolên sînoran analîz bikin:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

Di cih de pêşdîtinê bikin an grafîka SVG ya berawirdkirina her sê pirtûkxaneyan bar bikin û belgeya nirxandinê nû bikin:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
