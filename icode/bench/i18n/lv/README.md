# icode/bench

MoonBit serializācijas veiktspējas testu komplekts, kas vienā un tajā pašā datu kopumā salīdzina `icode`, `moonbitlang/protobuf` un standarta bibliotēkas `@json` veiktspēju un izmēru.

## Testa datu kopa

- `log`: 10 000 strukturētu piekļuves žurnāla ierakstu
- `mesh`: 25 000 3D trijstūru virsotņu režģa
- `minecraft_savedata`: 500 dziļi ielikti spēlētāju saglabātie dati
- `mk48`: 1000 reāllaika entītu un reljefa atjauninājumu kadri

## Novērtējuma izpilde

Atsevišķi Native un Wasm-GC vidē izpildiet izlaidības veiktspējas testus:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

Izpildiet visus kodēšanas un atkodēšanas apļveida pārbaudes un `@bench` dūmu testus:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## Veiktspējas analīze un diagrammu ģenerēšana

Savāciet Native Time Profiler karsto punktu paraugus (macOS `xctrace`):

```bash
moon run --release --target native --profile icode/bench
```

Eksportējiet Wasm-GC teksta starpkodu (WAT), lai analizētu iekšējo iekļaušanu un robežpārbaudes:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

Skatīt vietēji vai augšupielādēt trīs bibliotēku salīdzinājuma SVG diagrammu un atjaunināt novērtējuma dokumentāciju:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
