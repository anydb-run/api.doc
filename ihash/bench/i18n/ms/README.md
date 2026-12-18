# ihash/bench

Kit penanda aras untuk penjanaan aliran kunci dan cincangan berkelajuan tinggi bukan kriptografi, membandingkan daya pemprosesan antara [ihash](https://github.com/anydb-run/api/tree/main/ihash) dengan pustaka standard MoonBit `Hasher` serta pelaksanaan rujukan Rust.

## Cara menjalankan

Jalankan penanda aras mod pelepasan dalam persekitaran Native atau Wasm-GC:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Jalankan kumpulan kawalan Rust dan penilaian komprehensif rentas sasaran MoonBit:

```bash
bun ./ihash/bench/script/run.js
```

Pratonton atau jana carta SVG perbandingan, serta jalankan analisis prestasi:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## Item penilaian

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: perbandingan daya pemprosesan cincangan antara `@ihash.hash64` dengan pustaka standard `Hasher` pada panjang bait input yang berbeza
- `stream_1m`: daya pemprosesan `@ihash.Stream::fill` semasa menjana aliran kunci pseudo-rawak bersaiz 1 MiB secara berterusan
