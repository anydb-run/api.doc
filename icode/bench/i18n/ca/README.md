# icode/bench

Kit de proves de referència de serialització de MoonBit, que compara el rendiment i la mida d’`icode`, `moonbitlang/protobuf` i la biblioteca estàndard `@json` amb el mateix conjunt de dades.

## Conjunt de dades de prova

- `log`: 10.000 registres d’accés estructurats
- `mesh`: una graella de 25.000 vèrtexs de triangles 3D
- `minecraft_savedata`: 500 desaments de jugadors amb anidament profund
- `mk48`: 1.000 fotogrames d’actualització en temps real d’entitats i terreny

## Execució de l’avaluació

Executar les proves de referència en mode release tant a Native com a Wasm-GC:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

Executar totes les comprovacions de codificació i descodificació de mà a mà i les proves bàsiques de `@bench`:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## Anàlisi de rendiment i generació de gràfics

Recopilar mostres dels punts crítics del perfilador de temps de Native (`xctrace` a macOS):

```bash
moon run --release --target native --profile icode/bench
```

Exportar el codi intermediari en text (WAT) de Wasm-GC per analitzar les incorporacions i les comprovacions de límits:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

Vista prèvia local o càrrega dels gràfics SVG de comparació de les tres biblioteques i actualització de la documentació de l'avaluació:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
