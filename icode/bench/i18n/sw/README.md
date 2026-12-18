# icode/bench

Seti ya majaribio ya kulinganisha uandikishaji wa MoonBit, ikilinganisha utendaji na ukubwa wa `icode`, `moonbitlang/protobuf` na maktaba sanifu ya `@json` chini ya mkusanyiko uleule wa data.

## Mkusanyiko wa data ya majaribio

- `log`: rekodi 10,000 za matumizi zilizopangwa kimuundo
- `mesh`: gridi ya vijiti 25,000 vya pembetatu za 3D
- `minecraft_savedata`: faili 500 za uhifadhi wa wachezaji zilizojirarudia kina
- `mk48`: fremu 1,000 za sasisho kwa muda halisi za viumbe na ardhi

## Kuendesha tathmini

Endesha majaribio ya kulinganisha ya release kwenye Native na Wasm-GC kando:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

Endesha uhalalishaji wote wa kurudi-kwenda wa uandikishaji na uondokaji pamoja na majaribio ya msingi ya `@bench`:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## Uchambuzi wa utendaji na utengenezaji wa michoro

Chukua sampuli za sehemu zenye joto kutoka Native Time Profiler (macOS `xctrace`):

```bash
moon run --release --target native --profile icode/bench
```

Toa msimbo wa kati wa maandishi wa Wasm-GC (WAT) ili kuchambua uunganishaji wa ndani na ukaguzi wa mipaka:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

Angalia michoro ya SVG inayolinganisha maktaba tatu karibu au ipakie, kisha sasisha hati ya tathmini:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
