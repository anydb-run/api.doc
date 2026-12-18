# demo/app/gen

حزمة ربط لتوزيع مسارات RPC وتشفير/فكّ ترميز المعلمات، تم توليدها تلقائيًا بواسطة [hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) للتطبيق النموذجي، لا تَعَدِّلها يدويًا.

تجمع جميع الدوال غير المتزامنة العامة في [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) و [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe)، وتوفّر ثوابت معرفات دوال رقمية مستقرة، ومحوّلات نقاط نهاية الخادم، ودالة تثبيت بنقرة واحدة.

## إعادة التوليد

بعد تعديل تعريفات الواجهات في `demo/app/api`، شغّل مولّد الكود لتحديث هذه الحزمة وإعلانات الواجهة الأمامية:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## تصدير الواجهات

- `mount(router, cfg?)`: يثبّت مساري `PUT /todo` و`PUT /probe` على `@srv.Router` ويعيد الراوتر
- `todo_service(cfg?)` / `probe_service(cfg?)`: تنشئ على التوالي مثيلات `@core.RpcService` للمجموعتين المقابلتين
- `TodoHandler` / `ProbeHandler`: نوعان موزِّعان ثابتان يحققان `@core.RpcHandler`
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: ثوابت معرفات الدوال من نوع `UInt32` لكل إجراء عن بُعد
