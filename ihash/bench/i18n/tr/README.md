# ihash/bench

Kriptografik olmayan yüksek hızlı karma ve anahtar akışı üretme karşılaştırma paketi; [ihash](https://github.com/anydb-run/api/tree/main/ihash) ile MoonBit standart kütüphanesindeki `Hasher` ve Rust referans uygulamasının işleme kapasiteleri karşılaştırılır.

## Çalıştırma yöntemleri

Native veya Wasm-GC ortamında release karşılaştırmalı testini çalıştırın:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Rust kontrol grubunu ve MoonBit hedefler arası kapsamlı değerlendirmeyi çalıştırın:

```bash
bun ./ihash/bench/script/run.js
```

Karşılaştırmalı SVG grafiklerini önizleyin veya oluşturun, ayrıca performans analizini çalıştırın:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## Değerlendirme başlıkları

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: Farklı girdi bayt uzunluklarında `@ihash.hash64` ile standart kütüphane `Hasher` arasındaki özet işleme kapasitesi karşılaştırması
- `stream_1m`: `@ihash.Stream::fill` ile aralıksız 1 MiB sözde rastgele anahtar akışı oluşturma işleme kapasitesi
