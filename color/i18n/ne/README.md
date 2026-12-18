# color

छविकोडेक्सका लागि BT.601 रंग-क्षेत्र रूपान्तरण र द्विरेखिय क्राङ्मा अपसमपलिंग पुस्तकालय; बैकएन्ड अनुसार ARMv8 NEON र x86_64 AVX2 / AVX-512 (नेटिभ रनटाइम डिस्प्याच), Wasm SIMD128 र शून्य-ब्राञ्च LUT लुक्‌अप (Wasm-GC / JS) सम्बन्धतः सक्रिय गरिएको छ, र सबै टार्गेटको आउटपुट बीट-समान हुन्छ।

यसमा RGB8 / RGBA8 लाई मैक्रोब्लक-संरेखित YUV420 मा रूपान्तरण (`rgb_to_yuv420`, `rgba_to_yuv420`), YUV420 फुल-फ्रेम र पङ्क्ति-वार द्विरेखिय क्राङ्मा अपसमपलिंगबाट RGB8 / RGBA8 पुनर्स्थापना (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`), र सन्तृप्ति क्ल्याम्प तथा लुमिनान्स गणना उपकरणहरू समावेश छन्।

## प्रयोग उदाहरण

`moon.pkg` मा समावेश गर्नुहोस्:

```moonbit
import {
  "anydb/api/color",
}
```

RGB8 छविलाई YUV420 प्लेनमा कोड गरी, अपसमपलिंग गरेर RGBA8 मा पुनर्स्थापना गर्नुहोस्:

```moonbit
// RGB8 इनपुट र Y/U/V आउटपुट प्लेन तयार गर्नुहोस्
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// RGB8 रूपान्तरण गरी YUV420 प्लेन भर्नुहोस्
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// द्विरेखिय क्राङ्मा अपसमपलिंग गरेर RGBA8 पिक्सेल पुनर्स्थापना गर्नुहोस् (Alpha 0xFF ले भरेको)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## इन्टरफेस विवरण

- `clamp_byte(v)` / `rgb_to_y(r, g, b)` : पूर्णांक सन्तृप्ति क्ल्याम्प `[0, 255]` मा, र एकल पिक्सेल BT.601 स्टुडियो-स्विङ्ग लुमिनान्स गणना
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)` : कम्प्याक्ट वा स्टेप-सहित RGB8 / RGBA8 लाई मैक्रोब्लक-किनारा भर्ने Y/U/V प्लेनमा रूपान्तरण
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`：पूरै फ्रेम YUV420 को द्विरैखिक क्रोमिनेन्स अपसेम्पलिङ गरेर RGB8 / RGBA8 मा रूपान्तरण
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`：पङ्क्तिबद्ध रूपमा माथि–तलका क्रोमिनेन्स सन्दर्भ जोडेर स्ट्रिमिङ अपसेम्पलिङद्वारा RGB8 / RGBA8 पुनर्स्थापना

## प्रदर्शन मूल्याङ्कन

${ ./bench.md }

मूल्याङ्कनको स्रोत कोड र चार्ट तयार गर्ने स्क्रिप्ट [color/bench](https://github.com/anydb-run/api/tree/main/color/bench) मा हेर्नुहोस्।
