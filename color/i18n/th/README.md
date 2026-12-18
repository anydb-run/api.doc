# color

ไลบรารีแปลงพื้นที่สี BT.601 และอัปแซมเปิลล์ค่าโครเมชันแบบไบลิเนียร์สำหรับโค้ดเดอร์/ดีโค้ดเดอร์ภาพ โดยเปิดใช้งาน ARMv8 NEON และ x86_64 AVX2 / AVX-512（Native รันไทม์แจกจ่ายตามสภาพแวดล้อม）ตามแบ็กเอนด์แต่ละตัว รวมถึง Wasm SIMD128 และตาราง LUT แบบไม่แยกสาขา（Wasm-GC / JS） ผลลัพธ์ของทุกเป้าหมายจะตรงกันทีละบิต

รองรับ RGB8 / RGBA8 แปลงเป็น YUV420 ที่จัดแนวตามมหบล็อก（`rgb_to_yuv420`、`rgba_to_yuv420`）การอัปแซมเปิลล์ค่าโครเมชันแบบไบลิเนียร์ทั้งเฟรมและรายแถวเพื่อฟื้นฟูเป็น RGB8 / RGBA8（`yuv420_to_rgb`、`yuv420_to_rgba`、`yuv420_fancy_row_to_rgb`、`yuv420_fancy_row_to_rgba`）รวมถึงเครื่องมือจำกัดค่าอิ่มตัวและคำนวณความสว่าง

## ตัวอย่างการใช้งาน

นำเข้าใน `moon.pkg`：

```moonbit
import {
  "anydb/api/color",
}
```

เข้ารหัสภาพ RGB8 เป็นระนาบ YUV420 จากนั้นอัปแซมเปิลล์เพื่อฟื้นฟูเป็น RGBA8：

```moonbit
// เตรียมอินพุต RGB8 และระนาบเอาต์พุต Y/U/V
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// แปลง RGB8 และเติมข้อมูลลงในระนาบ YUV420
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// ใช้การอัปแซมเปิลล์ค่าโครเมชันแบบไบลิเนียร์เพื่อฟื้นฟูพิกเซล RGBA8（เติม Alpha เป็น 0xFF）
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## คำอธิบายอินเทอร์เฟซ

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`：จำกัดค่าจำนวนเต็มให้อยู่ในช่วง `[0, 255]` และคำนวณความสว่างแบบ BT.601 studio-swing สำหรับพิกเซลเดียว
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`：แปลง RGB8 / RGBA8 แบบกระชับหรือมีสเตรป（stride）ไปเป็นระนาบ Y/U/V ที่เติมขอบตามมหบล็อก
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`：อัปแซมเปิลล์ค่าโครเมชันแบบไบลิเนียร์ทั้งเฟรม YUV420 เพื่อแปลงเป็น RGB8 / RGBA8
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`：อัปแซมเปิลล์รายแถวแบบสตรีมโดยพิจารณาบริบทค่าโครเมชันจากแถวบนและล่าง เพื่อฟื้นฟูเป็น RGB8 / RGBA8

## การประเมินประสิทธิภาพ

${ ./bench.md }

ดูซอร์สโค้ดการประเมินและสคริปต์พล็อตกราฟได้ที่ [color/bench](https://github.com/anydb-run/api/tree/main/color/bench)
