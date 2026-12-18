# ihash/bench

Benchmarkpakke for ikkje-kryptografisk høg-hastigheits-hashing og nøkkelstraumsgenerering, som samanliknar gjennomstrøyminga til [ihash](https://github.com/anydb-run/api/tree/main/ihash) med `Hasher` i standardbiblioteket til MoonBit og referanseimplementasjonen i Rust.

## Korleis køyre

Køyre release-benchmarken under Native eller Wasm-GC:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Køyre Rust-kontrollgruppa og den tverrmålsbaserte heilsvurderinga av MoonBit:

```bash
bun ./ihash/bench/script/run.js
```

Førehandsvis eller generer SVG-diagram for samanlikning, og køyre ytelsesprofilering:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## Vurderingspunkt

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: Samanlikning av gjennomstrøyminga til `@ihash.hash64` og `Hasher` i standardbiblioteket ved ulike inndataleikdar i byte
- `stream_1m`: Gjennomstrøyminga når `@ihash.Stream::fill` kontinuerleg genererer 1 MiB med pseudotilfeldig nøkkelstraum
