# icode/bench

A MoonBit sorozatosítási benchmarkcsomagja ugyanazon adathalmazok mellett hasonlítja össze az `icode`, a `moonbitlang/protobuf` és a standard könyvtár `@json` teljesítményét és méretét.

## Tesztadathalmazok

- `log`: 10 000 strukturált hozzáférési naplóbejegyzés
- `mesh`: 25 000 csúcspontos, háromszögekből álló 3D-s háló
- `minecraft_savedata`: 500 mélyen ágyazott játékosmentés
- `mk48`: 1000 valós idejű entitás- és terepfrikképkocka

## Értékelés futtatása

Futtassa a release verziójú benchmarkot külön-külön Native és Wasm-GC környezetben:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

Futtassa az összes kódolási–dekódolási körútellenőrzést és az `@bench` füsttesztet:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## Teljesítményelemzés és diagramgenerálás

Gyűjtse be a Native Time Profiler forró pontjainak mintáit (macOS `xctrace`):

```bash
moon run --release --target native --profile icode/bench
```

Exportálja a Wasm-GC szöveges közteskódját (WAT) az inline hívások és határellenőrzések elemzéséhez:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

Tekintse meg helyben vagy töltse fel a három könyvtár összehasonlító SVG-diagramját, majd frissítse az értékelési dokumentációt:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
