# demo/app/gen

[hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) tomonidan namuna ilovasi uchun avtomatik yaratilgan RPC yo‘llarini taqsimlash va parametrlarni kodlash-dekodlash yordamchi paketi; qo‘lda tahrirlamang.

[demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) va [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) ichidagi barcha ochiq asinxron funksiyalarni umumlashtirib, barqaror raqamli funksiya ID konstantalari, server yo‘lak adapterlari hamda bitta buyruq bilan ulanadigan funksiyalarni taqdim etadi.

## Qayta yaratish

`demo/app/api` ostidagi interfeys ta’riflarini o‘zgartirgach, ushbu paket hamda frontend deklaratsiyalarini yangilash uchun kod yaratgichni ishga tushiring:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## Interfeyslarni eksport qilish

- `mount(router, cfg?)`: `PUT /todo` va `PUT /probe` yo‘llarini `@srv.Router` ga ulab, router’i qaytaradi
- `todo_service(cfg?)` / `probe_service(cfg?)`: mos ravishda tegishli guruhlarning `@core.RpcService` instanslarini tuzadi
- `TodoHandler` / `ProbeHandler`: `@core.RpcHandler` uchun statik taqsimlovchi turlarini amalga oshiradi
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: har bir masofaviy protseduraga oid `UInt32` funksiya ID konstantalari
