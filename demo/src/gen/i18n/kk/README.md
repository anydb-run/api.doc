# demo/app/gen

[hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) арқылы мысал қолданба үшін автоматты түрде жасалған RPC жолдарын тарату және параметрлерді кодтау-кодтан шығару жасасы пакеті, қолмен өңдемеңіз.

[demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) және [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) ішіндегі барлық ашық асинхронды функцияларды жинақтап, тұрақты сандық функция ID константаларын, серверлік нүкте адаптерлерін және функцияларды бір батырмамен тіркеу мүмкіндігін ұсынады.

## Қайта жасау

`demo/app/api` ішіндегі интерфейстер анықтамаларын өзгерткеннен кейін, осы пакет пен фронтенд мәлімдемелерін жаңарту үшін код жасаушыны іске қосыңыз:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## Интерфейсті экспорттау

- `mount(router, cfg?)`: `PUT /todo` және `PUT /probe` жолдарын `@srv.Router` объектісіне тіркеп, роутерді қайтарады
- `todo_service(cfg?)` / `probe_service(cfg?)`: тиісті топтарға арналған `@core.RpcService` инстанстарын құрады
- `TodoHandler` / `ProbeHandler`: `@core.RpcHandler` интерфейсінің статикалық таратушы типтерін іске асырады
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: әрбір қашықтан орындалатын процесске сәйкес `UInt32` функция ID константалары
