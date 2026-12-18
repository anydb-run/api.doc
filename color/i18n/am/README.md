# color

ለምስል ኮዲንግ/ዲኮዲንግ የተዘጋጀ የBT.601 ቀለም ስፔስ ሽግግርና የባይሊኒያር ክሮማ ላይ ማፍላት ላይብራሪ፤ በቦክኤንድ መሠረት ARMv8 NEON እና x86_64 AVX2 / AVX-512 (Native ሪንታይም ዲስፓቺ)፣ Wasm SIMD128 እና ዜሮ-ብራንች LUT ፍለጋ (Wasm-GC / JS) እያንዳንዱ ይጠቀማል፤ ሁሉም ዒላማዎች ቢት በቢት ተመሳሳይ ውጤት ይስጣሉ።

RGB8 / RGBA8 ወደ ማክሮብሎክ ማደራጀት የተደረገ YUV420 መቀየር (`rgb_to_yuv420`፣ `rgba_to_yuv420`)፣ YUV420 ሙሉ ፍሬምና በየመስመሩ የባይሊኒያር ክሮማ ላይ ማፍላት በመጠቀም ወደ RGB8 / RGBA8 መመለስ (`yuv420_to_rgb`፣ `yuv420_to_rgba`፣ `yuv420_fancy_row_to_rgb`፣ `yuv420_fancy_row_to_rgba`)፣ እንዲሁም ሳቹሬሽን ቁራጭና ብሪጋንስ ስሌት መሣሪያዎችን ያካትታል።

## የአጠቃቀም ምሳሌ

በ `moon.pkg` ውስጥ ያስገቡ፦

```moonbit
import {
  "anydb/api/color",
}
```

RGB8 ምስልን ወደ YUV420 ፕሌኖች ኮድ አድርገው፣ ከዚያም ላይ ማፍላት በመጠቀም ወደ RGBA8 ይመልሱት፦

```moonbit
// RGB8 ግብዓትን እና Y/U/V የውጤት ፕሌኖችን ዝግጁ አድርጉ
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// RGB8ን ቀይረው YUV420 ፕሌኖችን ሙሉ አድርጉ
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// የባይሊኒያር ክሮማ ላይ ማፍላት በመጠቀም RGBA8 ፒክሰሎችን ይመልሱ (Alphaን 0xFF ይሞሉ)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## የኢንተርፌስ ማብራሪያ

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`፦ የሙሉ ቁጥርን ወደ `[0, 255]` በሳቹሬሽን የመቁረጥና የአንድ ፒክሰል BT.601 studio-swing ብሪጋንስ ስሌት
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`፦ ጥጥ ወይም በስፓስት ያለው RGB8 / RGBA8ን ወደ ማክሮብሎክ ጠርዝ የተሞላ Y/U/V ፕሌን መቀየር
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`፦ ሙሉ YUV420 ፍሬምን በባይሊኒያር ክሮማ ላይ ማፍላት ወደ RGB8 / RGBA8 መቀየር
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`፦ በየመስመሩ የላይና የታች ክሮማ ዐውድን በማጣመር በስትሪም ሁኔታ ላይ ማፍላት ደረጃ ላይ ወደ RGB8 / RGBA8 መመለስ

## የአፈጻጸም ግምገማ

${ ./bench.md }

የግምገማ የሶርስ ኮድና የስእል ስክሪፕት [color/bench](https://github.com/anydb-run/api/tree/main/color/bench) ውስጥ ይገኛል።
