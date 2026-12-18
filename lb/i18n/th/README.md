# lb

ไลบรารี load balancing และ exponential backoff ที่เขียนด้วย MoonBit ล้วนๆ โดยไม่มี dependency ภายนอก รองรับ target ทั้ง Native, Wasm-GC, Wasm และ JS พร้อมกัน.

แยกอัลกอริทึม smooth weighted round-robin, uniform และ weighted random shuffle รวมถึง truncated exponential backoff แบบ jitter ออกมาโดยไม่ผูกกับ system clock หรือ random source ทำให้เขียน unit test แบบ deterministic และ reuse ข้าม platform ได้สะดวก.

## ตัวอย่างการใช้งาน

นำเข้าใน `moon.pkg`:

```moonbit
import {
  "anydb/api/lb",
}
```

กำหนดค่า exponential backoff และ smooth weighted round-robin scheduler:

```moonbit
// คำนวณ delay การ reconnect ในรอบ attempt โดยถูก cap ที่ค่าสูงสุดและใช้ jitter strategy
let backoff = @lb.Backoff(base_ms=100, max_ms=5000, jitter=@lb.Jitter::Equal)
let wait_ms = backoff.delay_ms(2)

// สร้าง smooth weighted round-robin scheduler ตามน้ำหนัก
let swrr = @lb.Swrr([5, 1, 1])
let next_node = swrr.next()

// คำนวณลำดับ failover ของ candidate node slice แบบ in-place
let tier = [0, 1, 2]
swrr.order_subset(tier)
```

## อัลกอริทึมและคุณสมบัติ

- `Swrr` ใช้ fast path แบบ constant-time cursor polling เมื่อทุก node มีน้ำหนักเท่ากัน และรักษาท่า smooth distribution เมื่อน้ำหนักไม่เท่ากัน เพื่อป้องกัน node น้ำหนักสูงถูกเลือกติดกันเป็นชุด
- `Swrr::order_subset`, `uniform_shuffle` และ `weighted_shuffle` รองรับการจัดเรียงใหม่แบบ in-place ตามช่วง index โดยไม่มีการ allocate slice เพิ่มเติม
- `Backoff::delay_ms` ใช้ bit operation ตัดค่าเพดานร่วมกับ `Int64` arithmetic ป้องกัน shift overflow รองรับ jitter แบบ `None`, `Full` และ `Equal`

## คำอธิบาย interface

### Backoff เอกซ์โพเนนเชียลแบบจำกัดเพดาน

- `Jitter`: enum โหมด jitter (`None`, `Full`, `Equal`)
- `Backoff(base_ms?, max_ms?, jitter?)` / `delay_ms(attempt, rand_uint64?)`: สร้าง config และคำนวณค่า backoff เป็นมิลลิวินาที

### Smooth Weighted Round-Robin และ Shuffle

- `Swrr(weights)` / `is_all_unit_weight()` / `reset()`: สร้างและรีเซ็ต scheduler state
- `Swrr::next(eligible?)` / `Swrr::order_subset(indices, start?, end?)`: เลือก node ถัดไปหรือจัดลำดับความสำคัญของ candidate slice
- `uniform_shuffle(indices, rand_int, start?, end?)` / `weighted_shuffle(indices, weight_of, rand_int64, start?, end?)`: shuffle แบบ uniform และ weighted โดยไม่คืนชิ้นเดิม

### ประเภท error

- `LbError`: ประกอบด้วย `InvalidBackoff` และ `InvalidWeights` พร้อม method `message()`

ดู source code และ tests ที่ [lb](https://github.com/anydb-run/api/tree/main/lb).
