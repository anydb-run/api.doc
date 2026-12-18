# blake3/bench

BLAKE3 क्रिप्टोग्राफिक हैशिंग और ब्लॉक-सबट्री मर्ज प्रदर्शन बेंचमार्क सूट, जो क्रॉस-टारगेट थ्रूपुट मापता है और आधिकारिक Rust `blake3` तथा `b3_tree` से तुलनात्मक मूल्यांकन करता है।

मुख्य लाइब्रेरी [blake3](https://github.com/anydb-run/api/tree/main/blake3) में है, सामान्य बेंचमार्क टूल [bench](https://github.com/anydb-run/api/tree/main/bench) में देखें।

## चलाने का तरीका

Native या Wasm-GC के तहत release बेंचमार्क चलाएँ (JSON मेट्रिक्स आउटपुट होता है):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Rust कंट्रोल ग्रुप और MoonBit क्रॉस-टारगेट समग्र मूल्यांकन चलाएँ:

```bash
bun ./blake3/bench/script/run.js
```

स्थानीय रूप से पूर्वावलोकन करें या तुलनात्मक SVG चार्ट जेनरेट करें, साथ ही हॉटस्पॉट सैंपलिंग और WAT विश्लेषण भी चलाएँ:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## मूल्यांकन आइटम

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: विभिन्न इनपुट आकारों पर `@blake3.hash` का एकल सारांश थ्रूपुट
- `hash_blocks_4m`: बड़े पेलोड पर `@blake3.hash_blocks` द्वारा सभी सब-ब्लॉक हैश आउटपुट करने में लगने वाला समय
- `merge_root`: `@blake3.merge_root` द्वारा सब-ब्लॉक सारांश ऐरे पर Merkle ट्री मर्ज करने में लगने वाला समय
