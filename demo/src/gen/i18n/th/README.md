# demo/app/gen

แพ็กเกจตัวเชื่อม (glue) สำหรับการกระจายเส้นทาง RPC และการเข้ารหัส/ถอดรหัสพารามิเตอร์ ที่ [hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) สร้างขึ้นโดยอัตโนมัติสำหรับแอปพลิเคชันตัวอย่าง ห้ามแก้ไขด้วยตนเอง

รวบรวมฟังก์ชันอะซิงโครนัสที่เปิดเผยทั้งหมดใน [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) และ [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) โดยให้ค่าคงที่ ID ฟังก์ชันตัวเลขที่เสถียร อะแดปเตอร์เอนด์พอยต์ฝั่งเซิร์ฟเวอร์ และฟังก์ชันติดตั้งแบบคลิกเดียว

## สร้างใหม่

หลังจากแก้ไขคำจำกัดความอินเทอร์เฟซภายใต้ `demo/app/api` แล้ว ให้รันตัวสร้างโค้ดเพื่ออัปเดตแพ็กเกจนี้และคำประกาศฝั่งไคลเอนต์:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## อินเทอร์เฟซส่งออก

- `mount(router, cfg?)`: ติดตั้งเส้นทาง `PUT /todo` และ `PUT /probe` บน `@srv.Router` แล้วคืนค่าเราเตอร์
- `todo_service(cfg?)` / `probe_service(cfg?)`: สร้างอินสแตนซ์ `@core.RpcService` สำหรับแต่ละกลุ่มตามลำดับ
- `TodoHandler` / `ProbeHandler`: ประเภทตัวกระจายแบบสแตติกที่ implement `@core.RpcHandler`
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: ค่าคงที่ ID ฟังก์ชัน `UInt32` สำหรับแต่ละกระบวนการระยะไกล
