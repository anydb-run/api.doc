# ihash/bench

ชุดทดสอบประสิทธิภาพสำหรับแฮชความเร็วสูงที่ไม่ใช่เชิงวิทยาการเข้ารหัสและการสร้างสตรีมคีย์ โดยเปรียบเทียบปริมาณงานระหว่าง [ihash](https://github.com/anydb-run/api/tree/main/ihash) กับ `Hasher` ในไลบรารีมาตรฐานของ MoonBit และโค้ดอ้างอิงของ Rust.

## วิธีการรัน

รันการทดสอบประสิทธิภาพเวอร์ชัน release ภายใต้ Native หรือ Wasm-GC:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

รันกลุ่มเปรียบเทียบของ Rust และการประเมินผลแบบข้ามเป้าหมายของ MoonBit:

```bash
bun ./ihash/bench/script/run.js
```

ดูตัวอย่างหรือสร้างแผนภูมิ SVG แบบเปรียบเทียบ รวมถึงรันการวิเคราะห์ประสิทธิภาพ:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## รายการที่ประเมิน

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: การเปรียบเทียบปริมาณงานของแฮชสำหรับ `@ihash.hash64` และ `Hasher` ในไลบรารีมาตรฐานภายใต้ขนาดข้อมูลอินพุตที่ต่างกัน
- `stream_1m`: ปริมาณงานของ `@ihash.Stream::fill` ในการสร้างสตรีมคีย์เสมือนสุ่มขนาด 1 MiB อย่างต่อเนื่อง
