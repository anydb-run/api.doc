# ihash/bench

Криптографиялык эмес жогорку ылдамдыктагы хештөө жана ачкыч агымын түзүү эталондук топтому, [ihash](https://github.com/anydb-run/api/tree/main/ihash) менен MoonBit стандарттык китепканасындагы `Hasher` жана Rust шилтеме ишке ашырылышын өндүрүмдүүлүк жагынан салыштырат.

## Иштетүү ыкмасы

Native же Wasm-GC режиминде release эталондук тестин иштетүү:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Rust салыштырмалуу тобун жана MoonBit'тин ар түрдүү платформалардагы комплекстүү баалоосун иштетүү:

```bash
bun ./ihash/bench/script/run.js
```

Салыштыруучу SVG диаграммасын алдын ала көрүү же түзүү, ошондой эле өндүрүмдүүлүктү талдоо:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## Баалоо көрсөткүчтөрү

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: киргизилген байттардын ар кандай узундугунда `@ihash.hash64` менен стандарттык китепканадагы `Hasher`дин хеш дайымдарын эсептөө ылдамдыгын салыштыруу
- `stream_1m`: `@ihash.Stream::fill` аркылуу 1 MiB жасалма кокустук ачкыч агымын үзгүлтүксүз түзүүдөгү өндүрүмдүүлүк
