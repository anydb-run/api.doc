# bench

ไลบรารีช่วยสำหรับการวัดประสิทธิภาพระดับไมโครที่ใช้ร่วมกันข้ามซูปเพกเกจ จัดหาตัวจับเวลาค่ามัธยฐานแบบปรับตัวเอง ตัวสร้างข้อมูลทดสอบแบบกำหนดค่าได้ และเครื่องมือจัดรูปแบบตัวชี้วัด JSON รองรับเป้าหมาย Native, Wasm, Wasm-GC และ JS

## ตัวอย่างการใช้งาน

นำเข้าใน `moon.pkg`:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

ใช้ตัวจับเวลาค่ามัธยฐานแบบปรับตัวเองเพื่อวัดเวลาที่ใช้ในเคอร์เนลแบบซิงโครนัสและอะซิงโครนัส พร้อมแสดงผลตัวชี้วัดแบบมีโครงสร้างที่เป็นมาตรฐาน:

```moonbit
// เตรียมอินพุตแบบกำหนดค่าได้และดำเนินการจับเวลาไมโครเบENCHMARKแบบปรับตัวเอง
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// แสดงผลตัวชี้วัด JSON ในรูปแบบปริมาณงานต่อไบต์
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## คำอธิบายอินเทอร์เฟซ

### การจับเวลาค่ามัธยฐานแบบปรับตัวเอง

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: ปรับจำนวนรอบการทำงานผ่านการวอร์มอัพครั้งเดียวหรือการปรับเทียบตามงบประมาณเวลา แล้วคืนค่า `(median_us, xor_sink)`
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: วัดเวลาค่ามัธยฐานเป็นไมโครวินาทีต่อรอบของภาระงานแบบอะซิงโครนัส

### ข้อมูลแบบกำหนดค่าได้และตัวชี้วัด JSON

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: สร้างลำดับไบต์เทียมสุ่มที่ทำซ้ำได้ข้ามการทดสอบเบENCHMARK
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: สร้างอ็อบเจกต์ JSON สำหรับผลลัพธ์เบENCHMARKมาตรฐาน

ดูซอร์สโค้ดและการทดสอบได้ที่ [bench](https://atomgit.com/anydb/api/tree/main/bench).
