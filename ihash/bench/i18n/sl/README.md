# ihash/bench

Benchmarkni komplet za hitro nekriptografsko hashiranje in generiranje ključnih tokov; primerja pretok [ihash](https://github.com/anydb-run/api/tree/main/ihash) s knjižnico `Hasher` v standardni knjižnici MoonBit in referenčno implementacijo v Rustu.

## Način izvajanja

Zagon release benchmarkov v Native ali Wasm-GC okolju:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Zagon Rustove kontrolne skupine in celovitega preizkusa prečelnih ciljev MoonBit:

```bash
bun ./ihash/bench/script/run.js
```

Predogled ali generiranje primerjalnega SVG grafikona ter zagon profiliranja zmogljivosti:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## Testne postavke

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: primerjava pretoka določkov `@ihash.hash64` in knjižnice `Hasher` v standardni knjižnici pri različnih dolžinah vhodnih bajtov
- `stream_1m`: pretok neprekinjenega generiranja 1 MiB psevdenačelnega ključnega toka s funkcijo `@ihash.Stream::fill`
