# icode/bench

Set de teste de referință pentru serializarea MoonBit, care compară performanța și dimensiunea `icode`, `moonbitlang/protobuf` și a bibliotecii standard `@json` pe același set de date.

## Set de date pentru testare

- `log`: 10.000 de înregistrări de acces structurate
- `mesh`: 25.000 de rețele de vârfuri de triunghiuri 3D
- `minecraft_savedata`: 500 de salvări de jucător cu imbricare profundă
- `mk48`: 1.000 de cadre de actualizare în timp real ale entităților și terenului

## Executarea evaluării

Executați testele de referință în modul release atât pe Native, cât și pe Wasm-GC:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

Executați toate verificările de codare-decodare bidirecționale și testele de fum `@bench`:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## Analiza performanței și generarea de grafice

Colectați eșantioanele de vârf de la Native Time Profiler (pe macOS, `xctrace`):

```bash
moon run --release --target native --profile icode/bench
```

Exportați codul intermediar text WAT pentru Wasm-GC pentru a analiza înlinierea și verificările de frontieră:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

Previzualizați local sau încărcați graficele SVG comparând cele trei biblioteci și actualizați documentația evaluării:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
