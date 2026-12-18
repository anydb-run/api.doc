# blake3/bench

BLAKE3 kriptografia-hash eta bloke-subzurreen batuketa errendimendu-benchmark multzoa, helburu arteko zabalera neurtzen duena eta Rusteko ofizial `blake3` eta `b3_tree`-ren aurka konparatzen duena.

Liburutegi nuklearra [blake3](https://github.com/anydb-run/api/tree/main/blake3) kokapenean dago; benchmark-tresna orokorrak, berriz, [bench](https://github.com/anydb-run/api/tree/main/bench) kokapenean.

## Exekuzio-modua

Exekutatu release benchmarka Native edo Wasm-GC moduan (JSON adierazleak emanez):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Exekutatu Rusteko kontrol-taldea eta MoonBit-en helburu anitzeko ebaluazio orokorra:

```bash
bun ./blake3/bench/script/run.js
```

Aurrebista edo sortu tokian bertan alderaketa-SVG grafikoa, baita exekutatu beroen laginketa eta WAT analisia ere:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## Ebaluazio-probak

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: sarrera-tamaina desberdinetan `@blake3.hash`-en laburpen bakarreko zabalera
- `hash_blocks_4m`: `@blake3.hash_blocks`-ek bloke handiko karga batean azpibloke guztien hashak emateko behar duen denbora
- `merge_root`: `@blake3.merge_root`-ek azpibloke-laburpenen array bati Merkle-zuhaitz-batueta egiteko behar duen denbora
