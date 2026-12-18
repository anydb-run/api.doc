# ihash/bench

’n Hoëspoed-niekriptografiese hash- en sleutelstroomgenereringsbenchmarkpakket wat [ihash](https://github.com/anydb-run/api/tree/main/ihash) se deurslag met MoonBit se standaardbibliotheek `Hasher` en die Rust-verwysingsimplementasie vergelyk.

## Bedieningsmetode

Voer die vrystellingsbenchmark uit onder Native of Wasm-GC:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Voer die Rust-kontrolegroep en MoonBit se oorkruisdoel-algehele evaluering uit:

```bash
bun ./ihash/bench/script/run.js
```

Voorskou of genereer die vergelykende SVG-grafieke en voer die prestasie-ontleding uit:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## Evalueringselemente

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: ’n Vergelyking van die opsommingdeurslag van `@ihash.hash64` en die standaardbibliotheek se `Hasher` by verskillende invoerbytetalgtes
- `stream_1m`: Die deurslag waarmee `@ihash.Stream::fill` aaneenlopend 1 MiB se skynwillekeurige sleutelstroom genereer
