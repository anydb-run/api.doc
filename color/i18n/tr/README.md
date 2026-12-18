# color

Görsel codec için BT.601 renk uzayı dönüşümü ve ikili lineer kromatik yeniden örnekleme kütüphanesi; arka planlara göre ARMv8 NEON ile x86_64 AVX2 / AVX-512 (Native çalışma zamanı dağıtımı), Wasm SIMD128 ve sıfır dallanmalı LUT tablo araması (Wasm-GC / JS) etkinleştirilir; tüm hedefler bit düzeyinde aynı çıktıyı üretir.

RGB8 / RGBA8'den makro blok hizalı YUV420'ye dönüşüm (`rgb_to_yuv420`, `rgba_to_yuv420`), YUV420 tam çerçeve ve satır bazında ikili lineer kromatik yeniden örnekleme ile RGB8 / RGBA8'e geri dönüşüm (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`), doygunluk kesme ve parlaklık hesaplama araçları içerir.

## Kullanım Örneği

`moon.pkg` içe aktarımı:

```moonbit
import {
  "anydb/api/color",
}
```

RGB8 görüntüsünü YUV420 düzlemine kodla, ardından yeniden örnekleme ile RGBA8'e geri dönüştür:

```moonbit
// RGB8 girdi ve Y/U/V çıktı düzlemlerini hazırla
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// RGB8 dönüşümünü yapıp YUV420 düzlemlerini doldur
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// İkili lineer kromatik yeniden örnekleme ile RGBA8 pikselleri geri getir (Alpha 0xFF ile doldurulur)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## Arayüz Açıklaması

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: Tamsayı doygunluk kesme `[0, 255]` aralığına sınırlama; tek piksel BT.601 stüdyo salınım parlaklık hesabı
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: Sıkışık veya adım aralıklı RGB8 / RGBA8'den makro blok kenar dolgulu Y/U/V düzlemleri
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: Tam çerçeve YUV420 ikili lineer kromatik yeniden örnekleme ile RGB8 / RGBA8'e dönüşüm
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`: Satır bazında üst/alt kromatik bağlamı kullanan akışkan yeniden örnekleme ile RGB8 / RGBA8'e geri dönüşüm

## Performans Değerlendirmesi

${ ./bench.md }

Değerlendirme kaynak kodu ve çizim betikleri için bkz. [color/bench](https://github.com/anydb-run/api/tree/main/color/bench).
