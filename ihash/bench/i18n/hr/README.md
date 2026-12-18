# ihash/bench

Referentni paket za brzo ne-kriptografsko haširanje i generiranje ključnih tokova; uspoređuje propusnost alata [ihash](https://github.com/anydb-run/api/tree/main/ihash) s propusnošću standardne biblioteke `Hasher` u MoonBitu i referentne implementacije u Rustu.

## Način pokretanja

Pokrenite referentne testove u release verziji na Native ili Wasm-GC platformi:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Pokrenite Rust kontrolnu skupinu i sveobuhvatan MoonBit višeciljni test:

```bash
bun ./ihash/bench/script/run.js
```

Pregledajte ili generirajte usporedni SVG grafikon te pokrenite profiliranje performansi:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## Stavke mjerenja

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: usporedba propusnosti izračunavanja sažetka pri različitim duljinama ulaznih bajtova — `@ihash.hash64` naspram standardne biblioteke `Hasher`
- `stream_1m`: propusnost kontinuiranog generiranja 1 MiB pseudoslučajnog ključnog toka putem `@ihash.Stream::fill`
