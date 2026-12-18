[rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) projesindeki dört veri setine (`log`, `mesh`, `minecraft_savedata`, `mk48`) dayanılarak Native (Apple M2 Max) ve Wasm-GC (moonrun release) ortamlarında `icode` ile resmi `moonbitlang/protobuf` ve standart kütüphane `@json` karşılaştırması:

- `moonbitlang/protobuf`'e göre: çift hedefli serileştirme geometrik ortalama iş hacmi 16,5x, ters serileştirme 10,8x arttı; ham boyut %57,5 küçüldü
- `core/json`'e göre: çift hedefli serileştirme geometrik ortalama iş hacmi 23,6x, ters serileştirme 28,8x arttı; ham boyut %87,6 küçüldü

![MoonBit serileştirme ve ters serileştirme iş hacmi karşılaştırması (Native ve Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBit kodlama boyutu karşılaştırması (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- `moonbitlang/protobuf`'e göre geometrik ortalama iş hacmi artışı: serileştirme 31,0x, ters serileştirme 8,9x
- `core/json`'e göre geometrik ortalama iş hacmi artışı: serileştirme 33,1x, ters serileştirme 26,7x

- `log` (10 bin yapılandırılmış günlük kaydı): serileştirme iş hacmi `icode` 2,34k ops/s / `protobuf` 56,3 ops/s / `json` 106 ops/s; ters serileştirme iş hacmi `icode` 1,84k ops/s / `protobuf` 187 ops/s / `json` 81,9 ops/s
- `mesh` (25 bin adet 3B üçgen): serileştirme iş hacmi `icode` 749 ops/s / `protobuf` 38,8 ops/s / `json` 17,4 ops/s; ters serileştirme iş hacmi `icode` 823 ops/s / `protobuf` 80,1 ops/s / `json` 20,0 ops/s
- `minecraft_savedata` (500 adet iç içe geçmiş oyuncu profili): serileştirme iş hacmi `icode` 2,96k ops/s / `protobuf` 64,8 ops/s / `json` 97,2 ops/s; ters serileştirme iş hacmi `icode` 1,95k ops/s / `protobuf` 189 ops/s / `json` 79,5 ops/s
- `mk48` (1 bin adet varlık güncellemesi): serileştirme iş hacmi `icode` 657 ops/s / `protobuf` 26,2 ops/s / `json` 15,8 ops/s; ters serileştirme iş hacmi `icode` 311 ops/s / `protobuf` 51,7 ops/s / `json` 13,9 ops/s

### Wasm-GC (moonrun · release)

- `moonbitlang/protobuf`'e göre geometrik ortalama iş hacmi artışı: serileştirme 8,8x, ters serileştirme 13,0x
- `core/json`'e göre geometrik ortalama iş hacmi artışı: serileştirme 16,8x, ters serileştirme 31,1x

- `log` (10 bin yapılandırılmış günlük kaydı): serileştirme iş hacmi `icode` 673 ops/s / `protobuf` 63,9 ops/s / `json` 80,5 ops/s; ters serileştirme iş hacmi `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64,5 ops/s
- `mesh` (25 bin adet 3B üçgen): serileştirme iş hacmi `icode` 346 ops/s / `protobuf` 54,3 ops/s / `json` 11,9 ops/s; ters serileştirme iş hacmi `icode` 551 ops/s / `protobuf` 39,9 ops/s / `json` 12,0 ops/s
- `minecraft_savedata` (500 adet iç içe geçmiş oyuncu profili): serileştirme iş hacmi `icode` 900 ops/s / `protobuf` 81,2 ops/s / `json` 81,0 ops/s; ters serileştirme iş hacmi `icode` 2,00k ops/s / `protobuf` 101 ops/s / `json` 57,5 ops/s
- `mk48` (1 bin adet varlık güncellemesi): serileştirme iş hacmi `icode` 253 ops/s / `protobuf` 31,2 ops/s / `json` 8,7 ops/s; ters serileştirme iş hacmi `icode` 309 ops/s / `protobuf` 25,8 ops/s / `json` 7,9 ops/s

### Kodlama boyutu ve deterministik özet

- `log` (10 bin yapılandırılmış günlük kaydı): `icode` 351,4 KiB (359805 B, fnv64 `4656c3b0436bcfb2`), `protobuf` 864,9 KiB (%59,4 tasarruf), `json` 1,76 MiB (%80,5 tasarruf)
- `mesh` (25 bin 3D üçgen): `icode` 1,00 MiB (1050106 B, fnv64 `cdc60e698f493558`), `protobuf` 1,67 MiB (%40,0 tasarruf), `json` 7,47 MiB (%86,6 tasarruf)
- `minecraft_savedata` (500 iç içe geçmiş oyuncu profili): `icode` 168,1 KiB (172086 B, fnv64 `ccb4ad8c8fd59e6a`), `protobuf` 599,2 KiB (%72,0 tasarruf), `json` 1,64 MiB (%90,0 tasarruf)
- `mk48` (1 bin varlık güncellemesi): `icode` 856,1 KiB (876601 B, fnv64 `379d8bf345a2631c`), `protobuf` 1,75 MiB (%52,2 tasarruf), `json` 9,21 MiB (%90,9 tasarruf)
