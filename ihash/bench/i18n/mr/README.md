# ihash/bench

गैर-क्रिप्टोग्राफिक उच्च-गती हॅशिंग आणि की-स्ट्रीम निर्मितीचा बेंचमार्क संच, ज्यात [ihash](https://github.com/anydb-run/api/tree/main/ihash) च्या थ्रूपुटची MoonBit प्रमाण लायब्ररीतील `Hasher` आणि Rust संदर्भ अंमलबजावणीशी तुलना केली जाते.

## चालवण्याची पद्धत

Native किंवा Wasm-GC अंतर्गत release बेंचमार्क चालवा:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Rust नियंत्रण गट आणि MoonBit क्रॉस-टार्गेट सर्वसमावेशक मूल्यांकन चालवा:

```bash
bun ./ihash/bench/script/run.js
```

तुलनात्मक SVG आलेखांचे पूर्वावलोकन किंवा निर्मिती करा, तसेच कार्यक्षमता विश्लेषण चालवा:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## मूल्यांकन प्रकल्प

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: विविध इनपुट बाइट लांबींवर `@ihash.hash64` आणि प्रमाण लायब्ररीतील `Hasher` यांच्या डाइजेस्ट थ्रूपुटची तुलना
- `stream_1m`: `@ihash.Stream::fill` द्वारे सलग 1 MiB खोटे-यादृच्छिक की-स्ट्रीम तयार करण्याचा थ्रूपुट
