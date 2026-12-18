# demo/app/gen

Пакети ёрирасони барои тақсимоти роҳҳои RPC ва рамзгузорӣ/рамзшикании параметрҳо, ки аз ҷониби [hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) барои барномаи намунавӣ ба таври худкор тавлид шудааст; лутфан дастӣ таҳрир накунед.

Ҳамаи функсияҳои асинхронии ошкорро аз [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) ва [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) ҷамъбаст карда, константаҳои устувори ID-и рақамии функсияҳо, адаптерҳои нуқтаҳои ниҳоии серверӣ ва функсияи насби яккаратаро пешниҳод мекунад.

## Аз нав тавлид кардан

Пас аз тағйир додани таърифи интерфейсҳо дар зери `demo/app/api`, генератори кодро иҷро карда, ин пакет ва эълоноти фронтендро навсозед:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## Содир кардани интерфейсҳо

- `mount(router, cfg?)`: роҳҳои `PUT /todo` ва `PUT /probe`-ро ба `@srv.Router` мебандад ва роутерро бармегардонад
- `todo_service(cfg?)` / `probe_service(cfg?)`: мутаносибан намунаҳои `@core.RpcService`-ро барои гурӯҳҳои дахлдор месозанд
- `TodoHandler` / `ProbeHandler`: навъҳои тақсимкунандаи статикӣ, ки `@core.RpcHandler`-ро амалӣ мекунанд
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: константаҳои ID-и функсияи `UInt32`, ки ба ҳар як раванди дурдаст мувофиқанд
