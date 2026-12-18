# ihash/bench

Криптографиялық емес жоғары жылдамдықтағы хэштеу мен кілт ағынын генерациялау бойынша салыстырмалы сынақ жиынтығы; [ihash](https://github.com/anydb-run/api/tree/main/ihash) өнімділігін MoonBit стандартты кітапханадағы `Hasher` және Rust анықтамалық іске асырылуымен салыстырады.

## Іске қосу тәсілі

Native немесе Wasm-GC ортасында release режиміндегі салыстырмалы сынақты іске қосу:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Rust бақылау тобын және MoonBit-тің нысаналар аралық кешенді бағалауын іске қосу:

```bash
bun ./ihash/bench/script/run.js
```

Салыстырмалы SVG диаграммасын алдын ала қарау немесе жасау, сондай-ақ өнімділікті талдауды іске қосу:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## Бағалау бағыттары

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`：кіріс байттарының әртүрлі ұзындықтарында `@ihash.hash64` пен стандартты кітапханадағы `Hasher` хэш-қорытындыларының өнімділігін салыстыру
- `stream_1m`：`@ihash.Stream::fill` арқылы үздіксіз 1 MiB тұжырымды кездейсоқ кілт ағынын генерациялау өнімділігі
