# ihash/bench

Abiadura handiko hash ez-kriptografikoen eta giltza-fluxuen sortzeko oinarrizko multzoa, [ihash](https://github.com/anydb-run/api/tree/main/ihash) MoonBit-en liburutegi estandarreko `Hasher`-rekin eta Rust-en erreferentzia-inplementazioarekin alderatzen du zama-iragankortasuna.

## Exekuzio-modua

Native-n edo Wasm-GC-n kaleratze-oinarrizkoak exekutatu:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Rust-en kontrol-taldea eta MoonBit-en helburu anitzeko ebaluazio integrala exekutatu:

```bash
bun ./ihash/bench/script/run.js
```

Alderaketa-SVG grafikoa aurrebista edo sortu, eta errendimendu-profila exekutatu:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## Ebaluazio-probak

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: sarrera-byte-luzera desberdinetan `@ihash.hash64`-ren eta liburutegi estandarreko `Hasher`-ren laburpenen zama-iragankortasun alderaketa
- `stream_1m`: `@ihash.Stream::fill`-ek jarraian sortutako 1 MiB-ko giltza-fluxu pseudoausazkoaren zama-iragankortasuna
