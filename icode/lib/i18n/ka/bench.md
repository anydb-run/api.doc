[rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) პროგრამაში მოცემული ოთხი მონაცემთა ნაკრების (`log`, `mesh`, `minecraft_savedata`, `mk48`) საფუძველზე, Native (Apple M2 Max) და Wasm-GC (moonrun release) გარემოებში `icode` შედარებულია ოფიციალურ `moonbitlang/protobuf`-სა და სტანდარტული ბიბლიოთეკის `@json`-თან:

- `moonbitlang/protobuf`-თან შედარებით: ორმაგი მიზნის სერიალიზაციის გეომეტრიული საშუალო გამტარუნარიანობა 16.5x-ით გაიზარდა, დესერიალიზაციისა — 10.8x-ით, ხოლო საწყისი მოცულობა 57.5%-ით შემცირდა
- `core/json`-თან შედარებით: ორმაგი მიზნის სერიალიზაციის გეომეტრიული საშუალო გამტარუნარიანობა 23.6x-ით გაიზარდა, დესერიალიზაციისა — 28.8x-ით, ხოლო საწყისი მოცულობა 87.6%-ით შემცირდა

![MoonBit-ის სერიალიზაციისა და დესერიალიზაციის გამტარუნარიანობის შედარება (Native და Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBit-ის კოდირების მოცულობის შედარება (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- `moonbitlang/protobuf`-თან შედარებით გეომეტრიული საშუალო გამტარუნარიანობის ზრდა: სერიალიზაცია 31.0x, დესერიალიზაცია 8.9x
- `core/json`-თან შედარებით გეომეტრიული საშუალო გამტარუნარიანობის ზრდა: სერიალიზაცია 33.1x, დესერიალიზაცია 26.7x

- `log` (10 ათასი სტრუქტურირებული ლოგი): სერიალიზაციის გამტარუნარიანობა `icode` 2.34k ops/s / `protobuf` 56.3 ops/s / `json` 106 ops/s; დესერიალიზაციის გამტარუნარიანობა `icode` 1.84k ops/s / `protobuf` 187 ops/s / `json` 81.9 ops/s
- `mesh` (25 ათასი 3D სამკუთხედი): სერიალიზაციის გამტარუნარიანობა `icode` 749 ops/s / `protobuf` 38.8 ops/s / `json` 17.4 ops/s; დესერიალიზაციის გამტარუნარიანობა `icode` 823 ops/s / `protobuf` 80.1 ops/s / `json` 20.0 ops/s
- `minecraft_savedata` (500 ჩაშენებული მოთამაშის პროფილი): სერიალიზაციის გამტარუნარიანობა `icode` 2.96k ops/s / `protobuf` 64.8 ops/s / `json` 97.2 ops/s; დესერიალიზაციის გამტარუნარიანობა `icode` 1.95k ops/s / `protobuf` 189 ops/s / `json` 79.5 ops/s
- `mk48` (1 ათასი ენტიტეტის განახლება): სერიალიზაციის გამტარუნარიანობა `icode` 657 ops/s / `protobuf` 26.2 ops/s / `json` 15.8 ops/s; დესერიალიზაციის გამტარუნარიანობა `icode` 311 ops/s / `protobuf` 51.7 ops/s / `json` 13.9 ops/s

### Wasm-GC (moonrun · release)

- `moonbitlang/protobuf`-თან შედარებით გეომეტრიული საშუალო გამტარუნარიანობის ზრდა: სერიალიზაცია 8.8x, დესერიალიზაცია 13.0x
- `core/json`-თან შედარებით გეომეტრიული საშუალო გამტარუნარიანობის ზრდა: სერიალიზაცია 16.8x, დესერიალიზაცია 31.1x

- `log` (10 ათასი სტრუქტურირებული ლოგი): სერიალიზაციის გამტარუნარიანობა `icode` 673 ops/s / `protobuf` 63.9 ops/s / `json` 80.5 ops/s; დესერიალიზაციის გამტარუნარიანობა `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64.5 ops/s
- `mesh` (25 ათასი 3D სამკუთხედი): სერიალიზაციის გამტარუნარიანობა `icode` 346 ops/s / `protobuf` 54.3 ops/s / `json` 11.9 ops/s; დესერიალიზაციის გამტარუნარიანობა `icode` 551 ops/s / `protobuf` 39.9 ops/s / `json` 12.0 ops/s
- `minecraft_savedata` (500 ჩაშენებული მოთამაშის პროფილი): სერიალიზაციის გამტარუნარიანობა `icode` 900 ops/s / `protobuf` 81.2 ops/s / `json` 81.0 ops/s; დესერიალიზაციის გამტარუნარიანობა `icode` 2.00k ops/s / `protobuf` 101 ops/s / `json` 57.5 ops/s
- `mk48` (1 ათასი ენტიტეტის განახლება): სერიალიზაციის გამტარუნარიანობა `icode` 253 ops/s / `protobuf` 31.2 ops/s / `json` 8.7 ops/s; დესერიალიზაციის გამტარუნარიანობა `icode` 309 ops/s / `protobuf` 25.8 ops/s / `json` 7.9 ops/s

### კოდირების მოცულობა და დეტერმინისტული შეჯამება

- `log` (10 000 სტრუქტურირებული ლოგი): `icode` 351.4 KiB (359805 B, fnv64 `4656c3b0436bcfb2`), `protobuf` 864.9 KiB (ეკონომია 59.4%), `json` 1.76 MiB (ეკონომია 80.5%)
- `mesh` (25 000 3D სამკუთხედი): `icode` 1.00 MiB (1050106 B, fnv64 `cdc60e698f493558`), `protobuf` 1.67 MiB (ეკონომია 40.0%), `json` 7.47 MiB (ეკონომია 86.6%)
- `minecraft_savedata`（500 ჩადგმული მოთამაშის პროფილი）：`icode` 168.1 KiB（172086 B，fnv64 `ccb4ad8c8fd59e6a`），`protobuf` 599.2 KiB（72.0%-ის დანაზოგი），`json` 1.64 MiB（90.0%-ის დანაზოგი）
- `mk48`（1 ათასი არსების განახლება）：`icode` 856.1 KiB（876601 B，fnv64 `379d8bf345a2631c`），`protobuf` 1.75 MiB（52.2%-ის დანაზოგი），`json` 9.21 MiB（90.9%-ის დანაზოგი）
