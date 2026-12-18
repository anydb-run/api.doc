# buf

ไลบรารีบัฟเฟอร์ไบต์แบบขยายได้ zero-copy, บัฟเฟอร์อ่านแบบสตรีมด้วยหน้าต่างเลื่อน และฟังก์ชันอ่านเขียนจำนวนเต็มแบบ little-endian / big-endian รองรับเป้าหมายทั้ง Native, Wasm-GC, Wasm และ JS

ใช้ `FixedArray[Byte]` เป็นพื้นที่จัดเก็บต่อเนื่องระดับล่าง ด้านเขียน `ByteBuf` รองรับเขียนจำนวนเต็มแบบ inline และกลับมาเติมค่าในตำแหน่งเดิม ด้านอ่าน `ReadBuf` ให้หน้าต่างเลื่อนที่มีเวลาเฉลี่ยเชิงเส้น พร้อมค้นหาจำนวนเต็ม, ASCII, UTF-8 และตัวแบ่งบรรทัดแบบ zero-copy โดยจะลดขนาดเพื่อคืนหน่วยความจำเมื่ออยู่ในสถานะว่าง

## ตัวอย่างการใช้งาน

นำเข้าใน `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
}
```

ใช้ `ByteBuf` ประกอบข้อความไบนารีและกลับมาเติมค่าความยาว ใช้ `ReadBuf` แยกวิเคราะห์แพ็กเก็ตข้อมูลแบบสตรีม:

```moonbit
// สร้างบัฟเฟอร์เขียนตามค่า capacity hint แล้วเขียน identifier, พิกัดความยาวสำรอง และ payload ตามลำดับ
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// ใช้บัฟเฟอร์อ่านแบบเลื่อนอ่านฟิลด์และตัวแบ่งบรรทัดแบบเพิ่มทีละส่วน
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## คำอธิบายอินเทอร์เฟซ

### บัฟเฟอร์เขียน

- `ByteBuf(capacity?)`: สร้างบัฟเฟอร์เขียนตามขนาดเริ่มต้นที่ระบุ (ถ้ามี)
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: ดูจำนวนไบต์ที่เขียนแล้ว, ขนาดพื้นที่จัดเก็บ และ `FixedArray[Byte]`
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: นำบัฟเฟอร์กลับมาใช้ใหม่, ปรับความยาว หรือลดขนาดเมื่อว่าง
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: เพิ่มไบต์เดียว, ชิ้นส่วนอาร์เรย์ขนาดคงที่, `BytesView`, ข้อความ UTF-8 และจำนวนเต็มฐานสิบแบบไม่จัดสรรหน่วยความจำใหม่
- `utf8_byte_length(text)`: คำนวณความยาว UTF-8 แบบไม่จัดสรรหน่วยความจำใหม่ ซึ่งตรงกับการใช้จำนวนไบต์ของ `write_string_utf8`
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: เพิ่มจำนวนเต็มแบบ little-endian และกลับมาเติมค่าในตำแหน่งเดิม
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: เพิ่มจำนวนเต็มแบบ big-endian และกลับมาเติมค่าในตำแหน่งเดิม
- `view()` / `to_bytes()`: คืนค่า `BytesView` แบบ zero-copy ของช่วงที่เขียนแล้ว หรือส่งออก `Bytes` ที่ไม่เปลี่ยนแปลง

### บัฟเฟอร์อ่านแบบเลื่อน

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: สร้างบัฟเฟอร์อ่านแบบสตรีมที่มีขนาดคงที่และขีดจำกัดการคืนหน่วยความจำเมื่อว่าง
- `push(chunk)` / `consume(n)` / `clear()`: เพิ่มส่วนข้อมูล, เลื่อนหน้าต่างการอ่านไปข้างหน้า และลดขนาดกลับสู่ขนาดคงที่เมื่อเกินขีดจำกัดแล้วอ่านจนหมด
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: ตรวจสอบหน้าต่างที่ยังไม่ได้อ่าน, อ่านด้วยดัชนี, สร้าง view แบบ zero-copy และการดึงไบต์
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: อ่านจำนวนเต็มแบบ big-endian และ little-endian โดยไม่มีการคัดลอก
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: แยกวิเคราะห์จำนวนเต็ม ASCII แบบมีเครื่องหมายฐานสิบโดยไม่จัดสรรหน่วยความจำใหม่ด้วยเทคนิค SWAR พร้อมตรวจสอบการล้นค่า
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: ตรวจสอบ ASCII แบบ zero-copy, เปรียบเทียบโดยไม่สนตัวพิมพ์ใหญ่-เล็ก และถอดรหัสสตริง
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: ค้นหาตำแหน่งของไบต์เดียว, CRLF และตัวแบ่งบรรทัดว่าง

### เครื่องมืออ่านเขียนบัฟเฟอร์คงที่และแปลงไบต์ข้อความ

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`: อ่านจำนวนเต็มที่ตำแหน่งออฟเซ็ตใน `BytesView`
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`: อ่าน/เขียนแบบ little-endian โดยตรงกับ `FixedArray[Byte]`
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`: แปลงระหว่างไบต์ Latin-1 และสตริง JS แบบหนึ่งไบต์ทั้งสองทิศทาง

## การทดสอบประสิทธิภาพ

${ ./bench.md }

ดูซอร์สโค้ดการทดสอบและสคริปต์สร้างกราฟได้ที่ [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench)
