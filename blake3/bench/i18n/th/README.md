# blake3/bench

ชุดทดสอบประสิทธิภาพการแฮชเชิงวิทยาการเข้ารหัส BLAKE3 และการรวมต้นไม้ย่อยแบบแบ่งบล็อก วัดปริมาณงานข้ามเป้าหมายและเปรียบเทียบผลกับ `blake3` และ `b3_tree` อย่างเป็นทางการของ Rust

ไลบรารีหลักอยู่ที่ [blake3](https://github.com/anydb-run/api/tree/main/blake3) และเครื่องมือทดสอบประสิทธิภาพทั่วไปดูได้ที่ [bench](https://github.com/anydb-run/api/tree/main/bench)

## วิธีการรัน

รันการทดสอบประสิทธิภาพแบบ release ภายใต้ Native หรือ Wasm-GC (ผลลัพธ์เป็นตัวชี้วัด JSON):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

รันชุดควบคุมของ Rust และการประเมินผลข้ามเป้าหมายแบบครอบคลุมของ MoonBit:

```bash
bun ./blake3/bench/script/run.js
```

เปิดดูตัวอย่างในเครื่องหรือสร้างแผนภูมิ SVG เปรียบเทียบ รวมถึงรันการสุ่มตัวอย่างจุดร้อนและการวิเคราะห์ WAT:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## รายการประเมินผล

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`：ปริมาณงานในการสร้างแฮช (digest) ครั้งเดียวของ `@blake3.hash` ที่ขนาดข้อมูลนำเข้าต่างกัน
- `hash_blocks_4m`：เวลาที่ใช้ของ `@blake3.hash_blocks` ในการสร้างแฮชของบล็อกย่อยทั้งหมดจากข้อมูลขนาดใหญ่
- `merge_root`：เวลาที่ใช้ของ `@blake3.merge_root` ในการรวมอาร์เรย์แฮชของบล็อกย่อยเป็นต้นไม้ Merkle
