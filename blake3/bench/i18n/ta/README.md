# blake3/bench

BLAKE3 கிரிப்டோகிராபிக் ஹேஷிங் மற்றும் துண்டு-மரக் கலப்பு செயல்திறன் அளவீட்டுத் தொகுப்பு; பல இலக்குகளுக்கு இடையிலான ஊடகவீதத்தை அளந்து, அதிகாரப்பூர்வ Rust `blake3` மற்றும் `b3_tree` ஆகியவற்றுடன் ஒப்பிட்டு மதிப்பிடுகிறது.

மைய நூலகம் [blake3](https://github.com/anydb-run/api/tree/main/blake3) இல் உள்ளது; பொது அளவீட்டுக் கருவி [bench](https://github.com/anydb-run/api/tree/main/bench) இல் காணலாம்.

## இயக்கும் முறை

Native அல்லது Wasm-GC கீழ் release அளவீட்டை இயக்கவும் (JSON அளவுருக்களை வெளியிடுகிறது)：

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Rust கட்டுப்பாட்டுக் குழு மற்றும் MoonBit பல-இலக்கு மொத்த மதிப்பீட்டை இயக்கவும்：

```bash
bun ./blake3/bench/script/run.js
```

உள்ளூரில் முன்னோட்டமாகப் பார்க்கவும் அல்லது ஒப்பீட்டு SVG வரைபடத்தை உருவாக்கவும்; மேலும் சூட்புப் புள்ளி மாதிரியெடுப்பு மற்றும் WAT பகுப்பாய்வையும் இயக்கவும்：

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## மதிப்பீட்டுப் பிரிவுகள்

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`：வெவ்வேறு உள்ளீட்டு அளவுகளில் `@blake3.hash`-இன் ஒருமுறை சுருக்க ஊடகவீதம்
- `hash_blocks_4m`：பெரிய தொகுதிச் சுமையில் `@blake3.hash_blocks` அனைத்து துணைத் தொகுதி ஹேஷ்களையும் வெளியிடுவதற்கு எடுக்கும் நேரம்
- `merge_root`：துணைத் தொகுதி சுருக்கப் பட்டியலில் Merkle மரக் கலப்பை `@blake3.merge_root` செய்வதற்கு எடுக்கும் நேரம்
