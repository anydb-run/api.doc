# blake3/bench

Kifaa cha kulinganisha utendaji wa heshi za kriptografia na kuunganisha miti ndogo ya vipande vya BLAKE3, kinachopima upitishaji kati ya malengo tofauti na kulinganisha na `blake3` rasmi ya Rust na `b3_tree`.

Kitabu cha msingi kiko katika [blake3](https://github.com/anydb-run/api/tree/main/blake3), na zana za jumla za vigezo vya utendaji ziko katika [bench](https://github.com/anydb-run/api/tree/main/bench).

## Jinsi ya kuendesha

Endesha kipimo cha release chini ya Native au Wasm-GC (husimulia viashiria vya JSON):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Endesha kikundi cha kulinganisha cha Rust na tathmini ya jumla ya malengo tofauti ya MoonBit:

```bash
bun ./blake3/bench/script/run.js
```

Ona ramani ya SVG ya kulinganisha au kuzalisha kompyutani, pamoja na kuendesha ukaguzi wa sehemu zenye gharama kubwa na uchanganuzi wa WAT:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## Vipimo

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: upitishaji wa mara moja wa `@blake3.hash` kwa ukubwa tofauti wa ingizo
- `hash_blocks_4m`: muda unaotumika na `@blake3.hash_blocks` kutoa hashi za vipande vyote kwenye mzigo mkubwa
- `merge_root`: muda unaotumika na `@blake3.merge_root` kufanya ulinganishaji wa mti wa Merkle kwenye orodha ya hashi za vipande
