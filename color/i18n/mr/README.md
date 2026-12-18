# color

प्रतिमा कोडिंग-डिकोडिंगसाठी BT.601 रंग-अवकाश रूपांतरण व द्विरेषीय क्रोमिनन्स अपसॅम्पलिंग लायब्ररी; बॅकएंडनुसार ARMv8 NEON व x86_64 AVX2 / AVX-512 (Native रनटाइम वितरण), Wasm SIMD128 व शून्य-शाखा LUT लूकअप (Wasm-GC / JS) सक्रिय; प्रत्येक टार्गेटचा आउटपुट बिट-समान आहे।

RGB8 / RGBA8 मधून मायक्रोब्लॉक-समायोजित YUV420 मध्ये रूपांतरण (`rgb_to_yuv420`, `rgba_to_yuv420`), YUV420 संपूर्ण-फ्रेम व रेषा-दर-रेषा द्विरेषीय क्रोमिनन्स अपसॅम्पलिंगद्वारे RGB8 / RGBA8 पुनर्स्थापन (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`), तसेच सॅच्युरेशन क्लॅम्पिंग व ब्रायटनेस गणना साधने समाविष्ट आहेत।

## वापराचे उदाहरण

`moon.pkg` मध्ये आयात करा:

```moonbit
import {
  "anydb/api/color",
}
```

RGB8 प्रतिमा YUV420 प्लेनमध्ये कोड करून, त्यानंतर अपसॅम्पल करून RGBA8 मध्ये पुनर्स्थापित करा:

```moonbit
// RGB8 इनपुट व Y/U/V आउटपुट प्लेन तयार करा
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// RGB8 रूपांतरण करून YUV420 प्लेन भरा
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// द्विरेषीय क्रोमिनन्स अपसॅम्पलिंग वापरून RGBA8 पिक्सेल पुनर्स्थापित करा (Alpha 0xFF ने भरा)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## इंटरफेस स्पष्टीकरण

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: पूर्णांकांना `[0, 255]` मध्ये सॅच्युरेट करून क्लॅम्प करणे, तसेच एकल-पिक्सेल BT.601 studio-swing ब्रायटनेस गणना
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: कॉम्पॅक्ट किंवा स्ट्राइडयुक्त RGB8 / RGBA8 मधून मायक्रोब्लॉक-किनारी पॅड केलेल्या Y/U/V प्लेनमध्ये रूपांतरण
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: संपूर्ण YUV420 फ्रेमवर द्विरेषीय क्रोमिनन्स अपसॅम्पलिंग करून RGB8 / RGBA8 मध्ये रूपांतरण
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`: रेषा-दर-रेषा वरच्या-खालच्या क्रोमिनन्स संदर्भासह प्रवाहाधारित अपसॅम्पलिंगद्वारे RGB8 / RGBA8 पुनर्स्थापन

## कार्यक्षमता मूल्यमापन

${ ./bench.md }

मूल्यमापन कोड व चार्टिंग स्क्रिप्ट [color/bench](https://github.com/anydb-run/api/tree/main/color/bench) येथे पाहा।
