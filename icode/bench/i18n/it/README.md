# icode/bench

Suite di benchmark per la serializzazione di MoonBit, che confronta le prestazioni e le dimensioni di `icode`, `moonbitlang/protobuf` e della libreria standard `@json` sullo stesso set di dati.

## Set di dati per i test

- `log`: 10.000 log di accesso strutturati
- `mesh`: 25.000 griglie di vertici di triangoli 3D
- `minecraft_savedata`: 500 salvataggi di giocatori con annidamento profondo
- `mk48`: 1.000 frame di aggiornamento in tempo reale di entità e terreno

## Esecuzione della valutazione

Eseguire i benchmark in modalità release sia su Native che su Wasm-GC:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

Eseguire tutte le verifiche di andata e ritorno di codifica/decodifica e i test smoke di `@bench`:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## Analisi delle prestazioni e generazione di grafici

Acquisire campioni hot spot dal Native Time Profiler (su macOS con `xctrace`):

```bash
moon run --release --target native --profile icode/bench
```

Esportare il codice intermedio testuale di Wasm-GC (WAT) per analizzare l'inlining e i controlli di confine:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

Anteprima locale o caricamento del grafico SVG di confronto tra le tre librerie e aggiornamento della documentazione di valutazione:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
