[rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) proiektuko lau datu-multzoetan (`log`, `mesh`, `minecraft_savedata` eta `mk48`) oinarrituta, Native (Apple M2 Max) eta Wasm-GC (moonrun release) inguruneetan, `icode` ofizial `moonbitlang/protobuf` eta liburutegi estandarreko `@json` konparatzen dira:

- `moonbitlang/protobuf`-ekin alderatuta: bi helburuko serializazio iragarkien batez besteko geometrikoaren igoera 16.5x, deseralizazioarena 10.8x, jatorrizko tamaina %57.5 txertuta
- `core/json`-ekin alderatuta: bi helburuko serializazio iragarkien batez besteko geometrikoaren igoera 23.6x, deseralizazioarena 28.8x, jatorrizko tamaina %87.6 txertuta

![MoonBit-en serializazio eta deseralizazio iragarkien konparaketa (Native eta Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBit-en kodearen bolumenaren konparazioa (icode, moonbitlang/protobuf eta JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- `moonbitlang/protobuf`-ekin alderatuta, batez besteko geometriko iragarkia igoera: serializazioa 31.0x, deseralizazioa 8.9x
- `core/json`-ekin alderatuta, batez besteko geometriko iragarkia igoera: serializazioa 33.1x, deseralizazioa 26.7x

- `log` (10.000 log egituratu): serializazio iragarkia `icode` 2.34k ops/s / `protobuf` 56.3 ops/s / `json` 106 ops/s; deseralizazio iragarkia `icode` 1.84k ops/s / `protobuf` 187 ops/s / `json` 81.9 ops/s
- `mesh` (25.000 3D triangelu): serializazio iragarkia `icode` 749 ops/s / `protobuf` 38.8 ops/s / `json` 17.4 ops/s; deseralizazio iragarkia `icode` 823 ops/s / `protobuf` 80.1 ops/s / `json` 20.0 ops/s
- `minecraft_savedata` (500 txertatutako jokalari-erregistro): serializazio iragarkia `icode` 2.96k ops/s / `protobuf` 64.8 ops/s / `json` 97.2 ops/s; deseralizazio iragarkia `icode` 1.95k ops/s / `protobuf` 189 ops/s / `json` 79.5 ops/s
- `mk48` (1.000 entitate-eguneratze): serializazio iragarkia `icode` 657 ops/s / `protobuf` 26.2 ops/s / `json` 15.8 ops/s; deseralizazio iragarkia `icode` 311 ops/s / `protobuf` 51.7 ops/s / `json` 13.9 ops/s

### Wasm-GC (moonrun · release)

- `moonbitlang/protobuf`-ekin alderatuta, batez besteko geometriko iragarkia igoera: serializazioa 8.8x, deseralizazioa 13.0x
- `core/json`-ekin alderatuta, batez besteko geometriko iragarkia igoera: serializazioa 16.8x, deseralizazioa 31.1x

- `log` (10.000 log egituratu): serializazio iragarkia `icode` 673 ops/s / `protobuf` 63.9 ops/s / `json` 80.5 ops/s; deseralizazio iragarkia `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64.5 ops/s
- `mesh` (25.000 3D triangelu): serializazio iragarkia `icode` 346 ops/s / `protobuf` 54.3 ops/s / `json` 11.9 ops/s; deseralizazio iragarkia `icode` 551 ops/s / `protobuf` 39.9 ops/s / `json` 12.0 ops/s
- `minecraft_savedata` (500 txertatutako jokalari-erregistro): serializazio iragarkia `icode` 900 ops/s / `protobuf` 81.2 ops/s / `json` 81.0 ops/s; deseralizazio iragarkia `icode` 2.00k ops/s / `protobuf` 101 ops/s / `json` 57.5 ops/s
- `mk48` (1.000 entitate-eguneratze): serializazio iragarkia `icode` 253 ops/s / `protobuf` 31.2 ops/s / `json` 8.7 ops/s; deseralizazio iragarkia `icode` 309 ops/s / `protobuf` 25.8 ops/s / `json` 7.9 ops/s

### Kodearen bolumena eta determinismo-digestoa

- `log` (10.000 egitura-erregistro): `icode` 351.4 KiB (359805 B, fnv64 `4656c3b0436bcfb2`), `protobuf` 864.9 KiB (%59.4 aurreztuta), `json` 1.76 MiB (%80.5 aurreztuta)
- `mesh` (25.000 3D triangelu): `icode` 1.00 MiB (1050106 B, fnv64 `cdc60e698f493558`), `protobuf` 1.67 MiB (%40.0 aurreztuta), `json` 7.47 MiB (%86.6 aurreztuta)
- `minecraft_savedata`（500 jokalari-profil murriztutakoak）：`icode` 168.1 KiB（172086 B，fnv64 `ccb4ad8c8fd59e6a`），`protobuf` 599.2 KiB（72.0% aurreztuta），`json` 1.64 MiB（90.0% aurreztuta）
- `mk48`（1 mila entitate-eguneratze）：`icode` 856.1 KiB（876601 B，fnv64 `379d8bf345a2631c`），`protobuf` 1.75 MiB（52.2% aurreztuta），`json` 9.21 MiB（90.9% aurreztuta）
