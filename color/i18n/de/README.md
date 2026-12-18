# color

Bibliothek für BT.601-Farbraumkonvertierung und bilineares Chroma-Upsampling für die Bildkodierung und -dekodierung, mit je nach Backend aktiviertem ARMv8 NEON und x86_64 AVX2 / AVX-512 (Native-Laufzeitverteilung), Wasm SIMD128 und branchfreier LUT-Nachschlagetabelle (Wasm-GC / JS); die Ausgabe aller Zielsysteme ist bitidentisch.

Enthält die Konvertierung von RGB8 / RGBA8 in makroblockausgerichtete YUV420 (`rgb_to_yuv420`, `rgba_to_yuv420`), bilineares Chroma-Upsampling von YUV420 für ganze Frames und zeilenweise zur Wiederherstellung von RGB8 / RGBA8 (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`) sowie Werkzeuge für Sättigungsbegrenzung und Helligkeitsberechnung.

## Anwendungsbeispiel

In `moon.pkg` einbinden:

```moonbit
import {
  "anydb/api/color",
}
```

RGB8-Bild in YUV420-Ebenen kodieren und durch Upsampling in RGBA8 wiederherstellen:

```moonbit
// RGB8-Eingang und Y/U/V-Ausgangsebenen vorbereiten
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// RGB8 konvertieren und YUV420-Ebenen füllen
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// RGBA8-Pixel durch bilineares Chroma-Upsampling wiederherstellen (Alpha auf 0xFF füllen)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## Schnittstellenbeschreibung

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: Ganzzahlige Sättigungsbegrenzung auf `[0, 255]` sowie BT.601-Studio-Swing-Helligkeitsberechnung pro Pixel
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: Kompakte oder mit Stride versehene Konvertierung von RGB8 / RGBA8 in Y/U/V-Ebenen mit Randfüllung für Makroblöcke
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: Bilineares Chroma-Upsampling des gesamten YUV420-Frames zur Konvertierung in RGB8 / RGBA8
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`: Zeilenweises Streaming-Upsampling unter Einbeziehung des chromatischen Kontexts der Nachbarzeilen zur Wiederherstellung von RGB8 / RGBA8

## Leistungsbewertung

${ ./bench.md }

Quellcode der Leistungsbewertung und Skripte für die Diagrammerstellung finden Sie unter [color/bench](https://github.com/anydb-run/api/tree/main/color/bench).
