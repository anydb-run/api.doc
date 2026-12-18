# icode/bench

MoonBit सिरियलाइजेसन बेन्चमार्क सुइट, एउटै डेटासेट भन्डलमा `icode`, `moonbitlang/protobuf` र मानक लाइब्रेरी `@json` को प्रदर्शन र आकारको तुलना गर्छ।

## परीक्षण डेटासेट

- `log`: १०,००० वटा संरचित एक्सेस लग
- `mesh`: २५,००० वटा 3D त्रिभुज वर्टेक्स ग्रिड
- `minecraft_savedata`: ५०० वटा गहिरो नेस्टेड खेलाडी सेभ डेटा
- `mk48`: १,००० वटा रियल-टाइम इन्स्ट्यान्स र टरेन अपडेट फ्रेम

## मूल्याङ्कन सञ्चालन

Native र Wasm-GC मा छुट्टाछुट्टै release बेन्चमार्क सञ्चालन गर्नुहोस्:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

सबै एन्कोड-डिकोड राउन्ड-ट्रिप सत्यापन र `@bench` स्मोक टेस्ट सञ्चालन गर्नुहोस्:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## प्रदर्शन प्रोफाइलिङ र चार्ट निर्माण

Native Time Profiler का हटस्पट स्याम्पल सङ्कलन गर्नुहोस् (macOS `xctrace`):

```bash
moon run --release --target native --profile icode/bench
```

Wasm-GC को टेक्स्ट मध्यवर्ती कोड (WAT) एक्सपोर्ट गरेर इनलाइनिङ र बाउन्ड्री चेक विश्लेषण गर्नुहोस्:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

स्थानीय रूपमा पूर्वावलोकन गर्नुहोस् वा तीनवटै लाइब्रेरीको तुलनात्मक SVG चार्ट अपलोड गरी मूल्याङ्कन दस्तावेज अपडेट गर्नुहोस्:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
