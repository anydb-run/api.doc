# demo/app/gen

[hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) tərəfindən nümunə tətbiq üçün avtomatik yaradılmış RPC marşrutlaşdırma və parameter kodlaşdırma/çözmə köməkçi paketidir, əl ilə redaktə etməyin.

[demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) və [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) qovşaqlarındakı bütün ictimai asinxron funksiyaları ümumiləşdirir; sabit rəqəmsal funksiya ID sabitləri, server ucu adapterləri və tək kliklə qoşma funksiyası təqdim edir.

## Yenidən generasiya edin

`demo/app/api` altındakı interfeys təriflərini dəyişdikdən sonra kod generatorunu işə salaraq bu paket və frontend bəyanatlarını yeniləyin:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## İxrac olunan interfeys

- `mount(router, cfg?)`: `PUT /todo` və `PUT /probe` marşrutlarını `@srv.Router`-a qoşur və marşrutlaşdırıcını qaytarır
- `todo_service(cfg?)` / `probe_service(cfg?)`: müvafiq qruplara aid `@core.RpcService` nümunələrini yaradır
- `TodoHandler` / `ProbeHandler`: `@core.RpcHandler`-i həyata keçirən statik paylayıcı tipləri
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: hər bir uzaq prosedura uyğun `UInt32` funksiya ID sabitləri
