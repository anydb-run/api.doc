# color

Libreria per la conversione dello spazio colore BT.601 e il campionamento ascendente bilineare della crominanza, rivolta alla codifica e decodifica di immagini; abilita rispettivamente ARMv8 NEON e x86_64 AVX2 / AVX-512 (distribuzione a runtime nativo), Wasm SIMD128 e ricerca in tabella LUT senza ramificazioni (Wasm-GC / JS), con output in bit identico per ogni target.

Include la conversione da RGB8 / RGBA8 a YUV420 allineato a macroblocchi (`rgb_to_yuv420`, `rgba_to_yuv420`), il ripristino da YUV420 a RGB8 / RGBA8 tramite campionamento ascendente bilineare della crominanza a frame completo e per riga (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`), oltre a strumenti per troncamento in saturazione e calcolo della luminosità.

## Esempio d'uso

Importare in `moon.pkg`:

```moonbit
import {
  "anydb/api/color",
}
```

Codificare un'immagine RGB8 nei piani YUV420, poi ripristinarla in RGBA8 tramite campionamento ascendente:

```moonbit
// Preparare l'input RGB8 e i piani di output Y/U/V
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// Convertire da RGB8 e riempire i piani YUV420
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// Ripristinare i pixel RGBA8 con campionamento ascendente bilineare della crominanza (Alpha riempito con 0xFF)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## Descrizione delle interfacce

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: troncamento in saturazione a intero su `[0, 255]` e calcolo della luminosità per singolo pixel BT.601 studio-swing
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: conversione compatta o con stride da RGB8 / RGBA8 a piani Y/U/V con riempimento ai bordi dei macroblocchi
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: conversione da YUV420 a frame completo a RGB8 / RGBA8 tramite campionamento ascendente bilineare della crominanza
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`: ripristino in streaming di RGB8 / RGBA8 per riga, combinando il contesto di crominanza superiore e inferiore

## Valutazione delle prestazioni

${ ./bench.md }

Per il codice sorgente di valutazione e gli script di tracciamento, vedere [color/bench](https://github.com/anydb-run/api/tree/main/color/bench).
