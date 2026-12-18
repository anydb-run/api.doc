# demo/app/gen

Pakêta glue ya belavkirina rêyên RPC û kodkirin-dekodkirina parametreyan e ku ji aliyê [hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) ve ji bo sepana nimûneyî bi awayekî otomatîk hatiye çêkirin; ji kerema xwe bi destan neguherînin.

Hemû fonksiyonên asînkron ên giştî yên di [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) û [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) de kom dike, û ji bo wan ID-yên fonksiyonê yên hejmarî yên stabîl, adaptörên xalên dawiyê yên serverê û fonksiyonên bi yek-klikê ve girêdanê peyda dike.

## Ji nû ve çêkirin

Piştî ku hûn pênaseyên interfeysê di bin `demo/app/api` de guherandin, generatora kodê bixebitînin da ku ev pakêt û pênaseyên aliyê pêşîn nûve bikin:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## Derxistina interfeysan

- `mount(router, cfg?)`: rêyên `PUT /todo` û `PUT /probe` li `@srv.Router` ve girêdide û routerê vedigere
- `todo_service(cfg?)` / `probe_service(cfg?)`: bi rêzê ve mînakên `@core.RpcService` ên komekên têkildar ava dikin
- `TodoHandler` / `ProbeHandler`: cureyên belavker ên statîk ên `@core.RpcHandler` pêk tînin
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: ID-yên fonksiyonê yên `UInt32` ên ji bo her pêvajoya dûr
