# icode/bench

ชุดทดสอบเกณฑ์การอนุกรมข้อมูลของ MoonBit เปรียบเทียบประสิทธิภาพและขนาดของ `icode`, `moonbitlang/protobuf` และไลบรารีมาตรฐาน `@json` ภายใต้ชุดข้อมูลเดียวกัน。

## ชุดข้อมูลทดสอบ

- `log`：รายการล็อกการเข้าถึงแบบมีโครงสร้าง 10,000 รายการ
- `mesh`：กริดจุดยอดสามเหลี่ยม 3D จำนวน 25,000 จุด
- `minecraft_savedata`：ไฟล์เซฟข้อมูลผู้เล่นแบบฝังตัวลึก 500 ไฟล์
- `mk48`：เฟรมอัปเดตเอนทิตีและภูมิทัศน์แบบเรียลไทม์ 1,000 เฟรม

## การรันการประเมิน

รันเกณฑ์ทดสอบ release ทั้งบน Native และ Wasm-GC：

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

รันการตรวจสอบตัวเข้ารหัส/ถอดรหัสแบบรอบทางทั้งหมดและทดสอบ smoke `@bench`：

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## การวิเคราะห์ประสิทธิภาพและการสร้างกราฟ

จับตัวอย่างจุดร้อนจาก Time Profiler บน Native（macOS `xctrace`）：

```bash
moon run --release --target native --profile icode/bench
```

ส่งออกโค้ดกลางแบบข้อความ Wasm-GC（WAT）เพื่อวิเคราะห์การอินไลน์และการตรวจสอบขอบเขต：

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

พรีวิวในท้องถิ่นหรืออัปโหลดกราฟ SVG เปรียบเทียบสามไลบรารีแล้วอัปเดตเอกสารการประเมิน：

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
