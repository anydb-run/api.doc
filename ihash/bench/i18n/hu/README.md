# ihash/bench

Nem kriptográfiai, nagysebességű hash- és kulcsfolyam-generálási benchmarkcsomag, amely az [ihash](https://github.com/anydb-run/api/tree/main/ihash) átviteli teljesítményét hasonlítja össze a MoonBit standardkönyvtár `Hasher` moduljával és a Rust referenciaimplementációval.

## Futtatás

A release benchmark futtatása Native vagy Wasm-GC környezetben:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

A Rust összehasonlító csoport és a MoonBit több célplatformos értékelés futtatása:

```bash
bun ./ihash/bench/script/run.js
```

Az összehasonlító SVG-diagram előnézeti megjelenítése vagy generálása, valamint teljesítményprofil futtatása:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## Értékelési elemek

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: Különféle bemeneti bájthosszok esetén az `@ihash.hash64` és a standardkönyvtár `Hasher` átviteli teljesítményének összehasonlítása
- `stream_1m`: Az `@ihash.Stream::fill` folyamatos 1 MiB-es pszeudováletlen kulcsfolyam-generálásának átviteli teljesítménye
