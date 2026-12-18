# icode/bench

MoonBit सीरियलाइज़ेशन बेन्चमार्क टेस्ट सूट, जिसमें एक ही डेटासेट बैच के तहत `icode`, `moonbitlang/protobuf` और स्टैंडर्ड लाइब्रेरी `@json` का प्रदर्शन और परिमाण तुलनात्मक रूप से मापा जाता है।

## टेस्ट डेटासेट

- `log`：10,000 संरचित एक्सेस लॉग
- `mesh`：25,000 3D त्रिभुज शीर्ष ग्रिड
- `minecraft_savedata`：500 गहरे-सतह नेस्टेड खिलाड़ी सेव फ़ाइल
- `mk48`：1,000 रीयल-टाइम इंटिटी और ट्रेन अपडेट फ्रेम

## बेंचमार्क चलाएँ

Native और Wasm-GC दोनों में release बेन्चमार्क क्रमशः चलाएँ:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

सभी एन्कोड/डिकोड राउंड-ट्राप सत्यापन तथा `@bench` स्मोक टेस्ट चलाएँ:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## प्रदर्शन प्रोफ़ाइलिंग और चार्ट निर्माण

Native Time Profiler के हॉटस्पॉट सैंपल एकत्र करें (macOS `xctrace`):

```bash
moon run --release --target native --profile icode/bench
```

Wasm-GC टेक्स्ट इंटरमीडिएट कोड (WAT) निर्यात करके इनलाइनिंग और बाउंडरी चेक का विश्लेषण करें:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

तीन लाइब्रेरी तुलना SVG चार्ट का स्थानीय पूर्वावलोकन करें या अपलोड करें तथा मूल्यांकन दस्तावेज़ अपडेट करें:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
