# blake3/bench

BLAKE3 kriptografik karma ve parçalı alt ağaç birleştirme performans benchmark paketi; hedefler arası iş hacmini ölçerek resmi Rust `blake3` ve `b3_tree` kütüphaneleriyle karşılaştırmalı değerlendirme yapar.

Çekirdek kütüphane [blake3](https://github.com/anydb-run/api/tree/main/blake3) adresinde, genel benchmark aracı ise [bench](https://github.com/anydb-run/api/tree/main/bench) adresinde yer almaktadır.

## Çalıştırma Yöntemleri

Native veya Wasm-GC altında release benchmark'ını çalıştırın (JSON metrikleri çıktısı):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Rust karşılaştırma grubunu ve MoonBit hedefler arası kapsamlı değerlendirmesini çalıştırın:

```bash
bun ./blake3/bench/script/run.js
```

Yerel önizleme yapın veya karşılaştırmalı SVG grafikleri oluşturun; ayrıca sıcak nokta örneklemesi ve WAT analizi çalıştırın:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## Değerlendirme Kalemleri

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: farklı girdi boyutlarında `@blake3.hash` tek özet iş hacmi
- `hash_blocks_4m`: `@blake3.hash_blocks`'in büyük yük parçalarında tüm alt blok karmalarını üretme süresi
- `merge_root`: `@blake3.merge_root`'un alt blok özet dizisi üzerinde Merkle ağacı birleştirme işlemi süresi
