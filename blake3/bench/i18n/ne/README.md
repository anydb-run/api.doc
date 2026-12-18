# blake3/bench

BLAKE3 क्रिप्टोग्राफिक ह्यास र ब्लक-अपवृक्ष संलयन कार्यसम्पादन मापन सेट, विभिन्न लक्ष्यमा थ्रुपुट मापन गरी आधिकारिक Rust `blake3` र `b3_tree` सँग तुलनात्मक मूल्याङ्कन।

मुख्य लाइब्रेरी [blake3](https://github.com/anydb-run/api/tree/main/blake3) मा छ, सामान्य मापन उपकरण [bench](https://github.com/anydb-run/api/tree/main/bench) मा पाइन्छ।

## सञ्चालन विधि

Native वा Wasm-GC मा release मापन चलाउनुहोस् (JSON सूचक आउटपुट):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Rust नियन्त्रण समूह र MoonBit को विभिन्न लक्ष्यबीचको समग्र मूल्याङ्कन चलाउनुहोस्:

```bash
bun ./blake3/bench/script/run.js
```

स्थानीय पूर्वावलोकन वा तुलनात्मक SVG चार्ट तयार पार्न, साथै हटस्पट स्याम्पलिङ र WAT विश्लेषण चलाउनुहोस्:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## मूल्याङ्कन परियोजनाहरू

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: विभिन्न इनपुट आकारमा `@blake3.hash` को एकपटक सारांश थ्रुपुट
- `hash_blocks_4m`: ठूलो पेलोडमा `@blake3.hash_blocks` ले सबै उप-ब्लक ह्यास आउटपुट गर्न लाग्ने समय
- `merge_root`: उप-ब्लक सारांश सरणीमा `@blake3.merge_root` ले Merkle वृक्ष संलयन गर्न लाग्ने समय
