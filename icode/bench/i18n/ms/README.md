# icode/bench

Suite benchmark pengawakan siri MoonBit, membandingkan prestasi dan saiz `icode`, `moonbitlang/protobuf` dengan pustaka standard `@json` di bawah set data yang sama.

## Set data ujian

- `log`: 10,000 log akses tersusun
- `mesh`: 25,000 grid verteks segi tiga 3D
- `minecraft_savedata`: 500 data simpanan pemain bersarang dalam
- `mk48`: 1,000 bingkai kemas kini entiti dan rupa bumi masa nyata

## Jalankan penilaian

Jalankan benchmark pelepasan di bawah Native dan Wasm-GC secara berasingan:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

Jalankan semua pengesahan bolak-balik enkode/decode dan ujian asap `@bench`:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## Profil prestasi dan penjanaan carta

Kumpul contoh hotspot Penprofil Masa Native (macOS `xctrace`):

```bash
moon run --release --target native --profile icode/bench
```

Eksport kod antara teks Wasm-GC (WAT) untuk menganalisis inlining dan semakan sempadan:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

Pratonton tempatan atau muat naik carta SVG perbandingan tiga pustaka dan kemas kini dokumen penilaian:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
