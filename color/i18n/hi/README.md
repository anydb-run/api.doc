# color

इमेज कोडिंग-डिकोडिंग के लिए BT.601 रंग-अवकाश रूपांतरण और द्विरेखीय क्रोमिनैन्स अपसैंपलिंग लाइब्रेरी, जो बैकएंड के अनुसार ARMv8 NEON और x86_64 AVX2 / AVX-512 (नेटिव रनटाइम वितरण), Wasm SIMD128 और ज़ीरो-ब्रांच LUT लुकअप (Wasm-GC / JS) को सक्षम करती है; सभी लक्ष्य आउटपुट के बिट्स समान हैं।

इसमें RGB8 / RGBA8 से मैक्रोब्लॉक-अलाइंन्ड YUV420 रूपांतरण (`rgb_to_yuv420`, `rgba_to_yuv420`), YUV420 के पूर्ण-फ़्रेम तथा पंक्ति-दर-पंक्ति द्विरेखीय क्रोमिनैन्स अपसैंपलिंग द्वारा RGB8 / RGBA8 पुनर्स्थापना (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`), साथ ही सैचुरेशन क्लैम्पिंग और चमक गणना उपकरण शामिल हैं।

## उपयोग का उदाहरण

`moon.pkg` में शामिल करें:

```moonbit
import {
  "anydb/api/color",
}
```

RGB8 इमेज को YUV420 प्लेन में एन्कोड करें, फिर अपसैंपल करके RGBA8 में पुनर्स्थापित करें:

```moonbit
// RGB8 इनपुट और Y/U/V आउटपुट प्लेन तैयार करें
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// RGB8 को रूपांतरित करके YUV420 प्लेन भरें
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// द्विरेखीय क्रोमिनैन्स अपसैंपलिंग से RGBA8 पिक्सेल पुनर्स्थापित करें (Alpha को 0xFF से भरें)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## इंटरफ़ेस विवरण

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: पूर्णांक मान को `[0, 255]` तक सैचुरेट-क्लैम्प करना, और एकल-पिक्सेल BT.601 स्टूडियो-स्विंग चमक गणना
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: कॉम्पैक्ट या स्ट्राइड-युक्त RGB8 / RGBA8 को मैक्रोब्लॉक किनारों पर पैड किए Y/U/V प्लेन में रूपांतरित करना
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: पूरे फ़्रेम के YUV420 को द्विरेखीय क्रोमिनैन्स अपसैंपलिंग से RGB8 / RGBA8 में रूपांतरित करना
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`: पंक्ति-दर-पंक्ति ऊपरी-निचले क्रोमिनैन्स संदर्भ के साथ स्ट्रीमिंग अपसैंपलिंग द्वारा RGB8 / RGBA8 पुनर्स्थापना

## प्रदर्शन मूल्यांकन

${ ./bench.md }

मूल्यांकन सोर्स कोड और प्लॉटिंग स्क्रिप्ट यहाँ देखें: [color/bench](https://github.com/anydb-run/api/tree/main/color/bench)।
