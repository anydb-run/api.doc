# ihash/bench

Viðmiðunarsafn fyrir hraðan, ódularfræðilegan hlekkjareikning og myndun lyklareyðslu, sem ber saman umsetningu [ihash](https://github.com/anydb-run/api/tree/main/ihash) við `Hasher` í staðalbók MoonBit og viðmiðunarútfærslu í Rust.

## Keyrsluaðferð

Keyra release-viðmiðunina í Native eða Wasm-GC:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Keyra Rust-stýringshóp og heildsmat MoonBit yfir margs konar markkerfi:

```bash
bun ./ihash/bench/script/run.js
```

Forskoða eða búa til samanburðar-SVG-gróf og keyra afköstagreiningu:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## Mæliatriði

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: samanburður á umsetningu `@ihash.hash64` og `Hasher` úr staðalbókinni við ólíkar lengdir inntaksbahta
- `stream_1m`: umsetning þegar `@ihash.Stream::fill` myndar samfellt 1 MiB af skynjanlegri lyklareyðslu
