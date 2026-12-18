# icode/bench

MoonBit serileştirme referans test paketi, aynı veri kümeleri üzerinde `icode`, `moonbitlang/protobuf` ve standart kütüphane `@json` performansını ve boyutunu karşılaştırır.

## Test veri setleri

- `log`：10.000 yapılandırılmış erişim kaydı
- `mesh`：25.000 3B üçgen tepe noktası ızgarası
- `minecraft_savedata`：500 derin iç içe geçmiş oyuncu kayıt dosyası
- `mk48`：1.000 gerçek zamanlı varlık ve arazi güncelleme karesi

## Değerlendirmeyi çalıştır

release referans testlerini sırasıyla Native ve Wasm-GC ortamlarında çalıştırın：

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

Tüm kodlama/çözme gidip-geli doğrulamasını ve `@bench` duman testlerini çalıştırın：

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## Performans profilleme ve grafik oluşturma

Native Time Profiler sıcak nokta örneklerini toplayın (macOS `xctrace`)：

```bash
moon run --release --target native --profile icode/bench
```

Wasm-GC metin ara kodunu (WAT) dışa aktararak satır içi ve sınır denetimlerini analiz edin：

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

Yerel önizleme yapın veya üç kütüphane karşılaştırmalı SVG grafiğini yükleyip değerlendirme belgesini güncelleyin：

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
