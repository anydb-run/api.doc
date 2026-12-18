# ihash/bench

அகிரிப்டோகிராஃபிக் அதிவேக ஹேஷிங் மற்றும் சாவி ஸ்ட்ரீம் உருவாக்க அளவீட்டுத் தொகுப்பு; [ihash](https://github.com/anydb-run/api/tree/main/ihash), MoonBit தரநூலக `Hasher` மற்றும் Rust குறிப்பு செயலாக்கத்தின் செயல்திறனை ஒப்பிடுகிறது.

## இயக்கும் முறை

Native அல்லது Wasm-GC கீழ் release அளவீட்டை இயக்கவும்:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Rust கட்டுப்பாட்டுக் குழுவையும் MoonBit குறுக்கு-இலக்கு மொத்த மதிப்பீட்டையும் இயக்கவும்:

```bash
bun ./ihash/bench/script/run.js
```

ஒப்பீட்டு SVG வரைபடத்தை முன்னோட்டமாகக் காண அல்லது உருவாக்கவும், மேலும் செயல்திறன் பகுப்பாய்வை இயக்கவும்:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## மதிப்பீட்டுப் பொருட்கள்

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: வெவ்வேறு நுழைவு பைட் நீளங்களில் `@ihash.hash64` மற்றும் தரநூலக `Hasher` ஆகியவற்றின் சுருக்க செயல்திறன் ஒப்பீடு
- `stream_1m`: `@ihash.Stream::fill` தொடர்ச்சியாக 1 MiB போலி-வழமை சாவி ஸ்ட்ரீமை உருவாக்கும் செயல்திறன்
