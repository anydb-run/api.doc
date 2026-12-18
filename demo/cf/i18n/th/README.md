# demo/cf

ตัวอย่างส่วนหลัง (backend) ที่อาศัย [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) สำหรับรัน RPC แบบ binary และ API Captcha บน Cloudflare Workers Wasm-GC พร้อมตรวจหาโหนด PostgreSQL และ Valkey ผ่าน `cloudflare:sockets` (ไม่โฮสต์ไฟล์สถิต)。

คำขอแบบไดนามิกผ่านบริดจ์ callback แบบ non-JSPI เข้าสู่โครูทินของ MoonBit เพื่อให้ได้การ route ทางธุรกิจที่สอดคล้องกับทางเข้าแบบ native และการสลับ failover ระหว่างโหนดหลายตัว。

การดีบักแบบคู่ front-end (เช่น `Captcha.hix`) ให้รัน `bun dev` ใน `~/rs/any/webc` แล้วใช้งานร่วมกับ `bun demo/cf/dev.js` ซึ่งรับฟังพอร์ต `18762` เป็นค่าเริ่มต้น。

## สถาปัตยกรรมและการนำกลับมาใช้ใหม่

- ไลบรารีปรับตัวสำหรับการตรวจสอบข้ามเป้าหมาย [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): ห่อหุ้มการแยกส่วน `PG_URL` และ `VK_URL` รวมถึงตรรกะการตรวจสอบหลายโหนด เพื่อให้ตัวอย่างนี้และ [demo/native](https://github.com/anydb-run/api/tree/main/demo/native) เรียกใช้ร่วมกันได้
- โค้ดเชื่อมต่อจุดเข้าใช้งาน [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): เมื่อเริ่มต้นโมดูลจะลงทะเบียน `@cf_sock.init_cf_sockets()`, `@demo_db.register()` และโรงงานกำหนดเส้นทาง พร้อมส่งออก `cf_on` และ `http_start` ไปยังโฮสต์
- ทางเข้าบริดจ์ซ็อกเก็ต [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js)：ติดตั้ง `cloudflare:sockets` บนพื้นฐานบริดจ์ HTTP ล้วน โดย [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) ส่งต่อคำขอตรงไปยังชั้นบริดจ์
- สคริปต์ส่วนกลางและเครื่องมือช่วยทดสอบ: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) รับผิดชอบการเข้ารหัสและถอดรหัสเฟรมไบนารีรวมถึงการแยกส่วนระบุฟังก์ชัน [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) ประกอบไดเรกทอรีรันไทม์ของ `workerd` และ [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) ให้บริการจำลองในเครื่อง

## การปรับปรุงประสิทธิภาพและขนาด

- คำสั่ง SIMD128 แบบฝัง: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) เปิดใช้งาน [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) สำหรับเป้าหมาย `wasm` และ `wasm-gc` โดยใช้คำสั่งเวกเตอร์ `@simd` เพื่อเร่งความเร็วในการดึงข้อมูลไบต์จากบัฟเฟอร์
- การตั้งค่าเริ่มต้นสำหรับการปรับปรุงแบบรวมศูนย์: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) และ [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) ดูแลชุดคุณสมบัติที่ Cloudflare Workers รองรับ และถูกเปิดใช้งานโดยค่าเริ่มต้นผ่าน [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) และ [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js)
- การสร้างแบบ Release ที่ตัดทอนและสมดุลกับการดีบัก: การสร้างแบบ Release จะเปิดใช้งาน `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` และ `--strip-*` เพื่อลบส่วนดีบักออก ส่วนการสร้างแบบ Debug จะใช้ `-O1 -g` เพื่อคงสัญลักษณ์ดีบักไว้ และสคริปต์รองรับการเขียนทับระดับการปรับปรุงด้วย `--opt`
- การปรับปรุงสตริงในขั้นตอนลิงก์: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) เปิดใช้งาน `use-js-builtin-string` และ `imported-string-constants` ร่วมกับ `wasm_esm_integration_builtins` เพื่อลดขนาดของบริดจ์สตริง

## คำอธิบายการตั้งค่า

- ชื่อ Worker เป้าหมาย: ส่งออก `CF_NAME` ในไฟล์ `demo/cf/conf/cf/CF.js` ในเครื่อง หรือเขียนทับด้วยตัวแปรสภาพแวดล้อม `CF_WORKER_NAME` หากไม่ได้ตั้งค่าจะกลับไปใช้ [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js)
- ข้อมูลประจำตัวของอินเทอร์เฟซ: ส่งออก `CF_TOKEN` และ `CF_ID` ใน `~/.config/token/cf.js`
- การตรวจจับฐานข้อมูลและแคช: กำหนดค่า `PG_URL` และ `VK_URL` ใน `demo/cf/conf/cf/env.js` หรือตัวแปรสภาพแวดล้อม โดยโหนดเพียร์หลายโหนดคั่นด้วยจุลภาคภาษาอังกฤษ [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) จะระบุค่าเหล่านี้เป็น `secret_text` เพื่ออัปโหลดและผูก

```sh
# ตัวอย่างสตริงเชื่อมต่อหลายโหนด
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## การรันและการปรับใช้

```sh
# รันการทดสอบ end-to-end ที่ครอบคลุม demo/native และ demo/cf (ตรวจสอบ SIMD128, RPC, Captcha และการ failover)
bun test ./demo/test.js

# เริ่ม workerd สำหรับพัฒนาแบบ local (รับฟัง http://127.0.0.1:18762 เป็นค่าเริ่มต้น)
bun demo/cf/dev.js

# คอมไพล์ผลลัพธ์ด้วยระดับการปรับแต่ง Debug และ Release แยกกัน
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# แพ็กเกจและปรับแต่ง อัปโหลดปรับใช้ไปยัง Cloudflare Workers และรันการตรวจสอบออนไลน์
bun demo/cf/dist.js
```
