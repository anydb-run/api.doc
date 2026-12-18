# buf/bench

ชุดทดสอบเปรียบเทียบประสิทธิภาพสำหรับบัฟเฟอร์ไบต์ความเร็วสูงและการสแกนแบบ zero-copy โดยเปรียบเทียบ [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` และ `ReadBuf`) กับ `@buffer.Buffer`, `BytesView` และตัวแยกส่วนค่าสเกลาร์ในไลบรารีมาตรฐาน

## วิธีการรัน

รันการทดสอบเปรียบเทียบในโหมด release ภายใต้ Native หรือ Wasm-GC:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

รันผ่านสคริปต์ทดสอบเพื่อแสดงแผนภูมิเปรียบเทียบหรือวิเคราะห์จุดที่ใช้ทรัพยากรสูง:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## รายการที่ประเมิน

- `push_u32_le_4k` / `push_u64_le_4k`: การเขียนจำนวนเต็มไม่มีเครื่องหมายขนาด 32 บิตและ 64 บิตแบบ little-endian เป็นชุด
- `push_bytes_64k` / `push_utf8_4k`: การเพิ่มไบต์สไลซ์ขนาดใหญ่และการเขียนสตริง ASCII/UTF-8 ที่เข้ารหัสแล้ว
- `frame_mux_4k`: การเขียนแพ็กเก็ตไบนารีหลายเฟรมแบบรวมช่องสัญญาณพร้อมการเติมค่าความยาวกลับ (`patch_uint32_le`)
- `find_byte_4k` / `find_crlf_4k`: การสแกนความเร็วสูงด้วย `ReadBuf` เพื่อหาไบต์เดี่ยว (`\n`) และตัวขึ้นบรรทัดใหม่ (`\r\n`)
- `parse_i64_64x18`: การแยกส่วนจำนวนเต็มฐานสิบในรูปแบบ ASCII เป็นชุดด้วย `ReadBuf::parse_ascii_int64`
