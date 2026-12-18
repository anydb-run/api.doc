# demo/app/gen

[hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) хэсгээс жишээ аппликэйшнд зориулж автоматаар үүсгэсэн RPC маршрутын тархалт болон параметрийн кодлол/декодлолын холбогч багц бөгөөд гараар засварлах хэрэггүй.

[demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) болон [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) хэсгүүд дэх бүх нээлттэй асинхрон функцийг нэгтгэн, тогтвортой тооны функцийн ID тогтмолууд, серверийн төгсгөл цэгийн адаптерууд болон нэг товшилтоор холбох функцийг хангана.

## Дахин үүсгэх

`demo/app/api` дорх интерфэйсийн тодорхойлолтыг өөрчилсөн үед кодын үүсгэгчийг ажиллуулж, энэ багц болон фронтендийн мэдэгдлийг шинэчлэнэ:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## Экспортолсон интерфэйсүүд

- `mount(router, cfg?)`: `PUT /todo` болон `PUT /probe` маршрутуудыг `@srv.Router`-д холбож, маршрутизаторыг буцаан өгнө
- `todo_service(cfg?)` / `probe_service(cfg?)`: харгалзах бүлэгт зориулсан `@core.RpcService` инстансыг бүтээнэ
- `TodoHandler` / `ProbeHandler`: `@core.RpcHandler`-ийг хэрэгжүүлсэн статик тархалтын төрлүүд
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: алсын процесс тус бүрт харгалзах `UInt32` функцийн ID тогтмолууд
