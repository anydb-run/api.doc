# icode/bench

MoonBit अनुक्रमणीकरण प्रमाण परीक्षण संच – समान डेटासेट्सच्या आधारे `icode`, `moonbitlang/protobuf` आणि मानक लायब्ररी `@json` यांच्या कार्यक्षमता व आकार यांची तुलना करतो.

## परीक्षण डेटासेट्स

- `log`: १०,००० संरचित प्रवेश लॉग्स
- `mesh`: २५,००० ३डी त्रिकोणी शिरोबिंदू मेश
- `minecraft_savedata`: ५०० खोलनेस्तळलेल्या खेलाडू सेव्ह फाइल
- `mk48`: १,००० थेट-काल entity आनी भूदृश्य अपडेट फ्रेम्स

## मूल्यमापन चालवण

Native आनी Wasm-GC हे दोन्ही खाली रिलीज प्रमाणपरीक्षण चालवा:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

सर्व एन्कोडिंग-डिकोडिंग राउंड-ट्रिप पडताळा आनी `@bench` स्मॉक टेस्ट चालवा:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## कार्यप्रोफाइलिंग आनी चार्ट तयारी

Native Time Profiler हॉटस्पॉट नमुने गोळा करा (macOS `xctrace`):

```bash
moon run --release --target native --profile icode/bench
```

Wasm-GC मध्यावकाश मटेक्स कोड (WAT) निर्यात करून इनलाईनिंग आनी बंधू तपासणी विश्लेषण करा:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

स्थानिकदृश्यात किंवा तीन-लायब्ररी तुलना SVG चार्ट्स अपलोड करून मूल्यमापन दस्तऐवज अद्यतन करा:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
