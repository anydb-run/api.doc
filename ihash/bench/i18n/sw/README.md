# ihash/bench

Seti ya vifaa vya kuzidi kwa hesabu ya kasi ya juu isiyo ya usimbaji siri na uozalishaji wa mtiririko wa funguo, ikilinganisha kasi ya utendaji ya [ihash](https://github.com/anydb-run/api/tree/main/ihash) na `Hasher` ya maktaba sanifu ya MoonBit pamoja na utekelezaji wa marejeo wa Rust.

## Jinsi ya kuendesha

Endesha kipimo cha kimaarufu cha release chini ya Native au Wasm-GC:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Endesha kikundi cha kulinganisha cha Rust na tathmini ya jumla ya MoonBit kwa matoleo tofauti:

```bash
bun ./ihash/bench/script/run.js
```

Angalia mapema au zalisha michoro ya SVG ya kulinganisha, na endesha uchanganuzi wa utendaji:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## Vipimo vya tathmini

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: kulinganisha kasi ya utendaji ya muhtasari kati ya `@ihash.hash64` na `Hasher` ya maktaba sanifu kwa urefu tofauti wa byte za ingizo
- `stream_1m`: kasi ya utendaji ya `@ihash.Stream::fill` inapozalisha mfululuo wa mtiririko wa funguo bandia wa 1 MiB
