# buf/bench

Suite de référence pour tampons d'octets haute performance et balayage sans copie, comparant [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` et `ReadBuf`) à la bibliothèque standard `@buffer.Buffer`, `BytesView` et les implémentations de parsing scalaire.

## Mode d'exécution

Exécuter les benchmarks release sous Native ou Wasm-GC :

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

Lancer via le script de benchmark pour générer des graphiques comparatifs ou analyser les points chauds :

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## Éléments évalués

- `push_u32_le_4k` / `push_u64_le_4k` : écriture par lots d'entiers non signés 32 et 64 bits en little-endian
- `push_bytes_64k` / `push_utf8_4k` : ajout de tranches d'octets volumineuses et écriture de chaînes encodées ASCII/UTF-8
- `frame_mux_4k` : écriture multiplexée de paquets binaires multi-trames avec retour de longueur (`patch_uint32_le`)
- `find_byte_4k` / `find_crlf_4k` : balayage rapide via `ReadBuf` d'un octet isolé (`\n`) et de la séquence de saut de ligne (`\r\n`)
- `parse_i64_64x18` : analyse par lots d'entiers décimaux ASCII via `ReadBuf::parse_ascii_int64`
