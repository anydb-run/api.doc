# icode/bench

MoonBit seriyalaşdırma benchmark test dəsti, eyni verilənlər dəsti altında `icode`, `moonbitlang/protobuf` və standart kitabxana `@json`-un performansını və həcmini müqayisə edir.

## Test verilənlər dəsti

- `log`：10 min strukturlu giriş loqu
- `mesh`：25 min 3D üçbucaq təpə nöqtəsi toru
- `minecraft_savedata`：500 dərin qəkilmiş oyunçu yaddaş faylı
- `mk48`：1 min real vaxt obyekt və relyef yeniləmə çərçivəsi

## Qiymətləndirmənin icrası

release benchmark-ını ayrı-ayrılıqda Native və Wasm-GC mühitlərində icra edin：

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

Bütün kodlaşdırma–kodun açılması qarşılıqlı yoxlamalarını və `@bench` siqaret testlərini icra edin：

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## Performans təhlili və diaqramların yaradılması

Native Time Profiler-ın aktiv nöqtə nümunələrini toplayın (macOS `xctrace`)：

```bash
moon run --release --target native --profile icode/bench
```

Wasm-GC mətnli aralıq kodunu (WAT) ixrac edib daxiletmə və sərhəd yoxlamalarını təhlil edin：

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

Üç kitabxananı müqayisə edən SVG diaqramını yerli olaraq nəzərdən keçirin və ya yükləyin, qiymətləndirmə sənədini yeniləyin：

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
