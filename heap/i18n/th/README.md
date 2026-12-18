# heap

ไลบรารี Min-Heap แบบทั่วไปและ Indexed Min-Heap ที่เขียนด้วย MoonBit ล้วน ๆ โดยไม่มีการพึ่งพาภายนอก รองรับเป้าหมายทั้ง Native, Wasm-GC, Wasm และ JS

`MinHeap` เป็นคิวลำดับความสำคัญขนาดเล็กพร้อมวิธีสร้าง Heap แบบ Floyd ที่ใช้เวลาเชิงเส้น ส่วน `IndexedHeap` รองรับการลบและการอัปเดตความสำคัญของสมาชิกใด ๆ ภายในเวลาแบบลอการิทึมผ่าน `Handle` ที่มีการตรวจสอบ Generation และ Epoch เหมาะสำหรับงานจัดตารางไทม์เอาต์แบบอะซิงโครนัสและการตัดการเชื่อมต่อที่ว่างงาน

## ตัวอย่างการใช้งาน

นำเข้าใน `moon.pkg`:

```moonbit
import {
  "anydb/api/heap",
}
```

การใช้ Min-Heap ทั่วไปและ Indexed Min-Heap ที่สามารถลบและแก้ไขได้แบบไดนามิก:

```moonbit
// สร้าง Heap ณ ที่ด้วยเวลาเชิงเส้นและดึงสมาชิกที่เล็กที่สุดออก
let min_heap = @heap.MinHeap::from_array([30, 10, 20])
let top = min_heap.pop()

// ใช้ IndexedHeap เพื่อจัดการ Handle ของงานที่สามารถยกเลิกหรือปรับความสำคัญได้ตลอดเวลา
let idx_heap : @heap.IndexedHeap[Int] = @heap.IndexedHeap()
let h1 = idx_heap.push(50)
let h2 = idx_heap.push(15)
let _ = idx_heap.update(h1, 5)
let _ = idx_heap.remove(h2)
let next = idx_heap.pop()
let _ = (top, next)
```

## การออกแบบและคุณสมบัติ

- การกรองลง (sift-down) และกรองขึ้น (sift-up) ใช้วิธีเลื่อนช่องว่าง (hole) เพื่อลดจำนวนครั้งที่ต้องเขียนค่ากลับลงในอาร์เรย์ในแต่ละการสลับ
- `IndexedHeap` ใช้สแต็กของช่องว่างที่ไม่ได้ใช้งานเพื่อนำพื้นที่จัดเก็บภายในกลับมาใช้ใหม่ และจะล้างการอ้างอิงทันทีเมื่อลบสมาชิกออก เพื่อให้ GC สามารถคืนหน่วยความจำได้
- `Handle` จะเก็บ Generation ของช่องและ Epoch ที่รีเซ็ตไว้ เพื่อป้องกันไม่ให้ Handle ที่ถูกลบหรือถูกล้างไปแล้วไปดำเนินการกับข้อมูลที่เขียนใหม่โดยไม่ได้ตั้งใจ

## คำอธิบายอินเทอร์เฟซ

### Min-Heap ทั่วไป

- `MinHeap(capacity?)` / `MinHeap::by(less, capacity?)`: สร้าง Heap ว่างตาม `Compare` หรือตัวเปรียบเทียบที่กำหนดเอง
- `MinHeap::from_array(items)` / `MinHeap::from_array_by(items, less)`: สร้าง Heap ด้วยเวลาเชิงเส้น
- `push(val)` / `pop()` / `peek()` / `replace_top(val)` / `length()` / `is_empty()` / `clear()`: การเพิ่มสมาชิก การดึงสมาชิกออก และการแทนที่สมาชิกบนสุดด้วยการกรองลงหนึ่งครั้ง

### Min-Heap แบบมีดัชนี (Indexed Min-Heap)

- `IndexedHeap(capacity?)` / `IndexedHeap::by(less, capacity?)`: สร้าง Indexed Min-Heap
- `push(val)`: แทรกสมาชิกและคืนค่า `Handle` แบบ opaque ที่สามารถใช้ระบุตำแหน่งได้
- `pop()` / `peek()` / `get(handle)` / `contains(handle)`: ค้นหาหรือดึงรายการที่เล็กที่สุดออก
- `remove(handle)` / `update(handle, val)`: ลบหรืออัปเดตโหนดตาม Handle ภายในเวลาแบบลอการิทึมแล้วจัดเรียงลำดับ Heap ใหม่ หาก Handle หมดอายุจะคืนค่า `None`
- `length()` / `is_empty()` / `clear()`: ตรวจสอบจำนวนสมาชิก ล้างและรีเซ็ต (ทำให้ Handle เก่าหมดอายุ)

ดูซอร์สโค้ดและไฟล์ทดสอบได้ที่ [heap](https://github.com/anydb-run/api/tree/main/heap)
