# demo/app/gen

[hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) тарабынан мисал колдонмолор үчүн автоматтык түрдө генерацияланган RPC жолдорун бөлүштүрүү жана параметрлерди коддоо-декоддоо боюнча байланыштыруучу пакет, кол менен өзгөртпөңүз.

[demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) жана [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) каталогдорундагы бардык ачык асинхрондук функцияларды жыйнап, туруктуу санарип функция ID константаларын, сервердик чекит адаптерлерин жана бир баскыч менен орнотуу функциясын сунуштайт.

## Кайра генерациялоо

`demo/app/api` астындагы интерфейс аныктамаларын өзгөрткөндөн кийин, бул пакетти жана фронтенд аныктамаларын жаңыртуу үчүн код генераторун иштетиңиз:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## Экспорттолгон интерфейс

- `mount(router, cfg?)`: `PUT /todo` жана `PUT /probe` жолдорун `@srv.Router`'го байланыштырып, роутерди кайтарат
- `todo_service(cfg?)` / `probe_service(cfg?)`: тиешелүү топторго таандык `@core.RpcService` инстанстарын түзөт
- `TodoHandler` / `ProbeHandler`: `@core.RpcHandler`'ди ишке ашырган статикалык бөлүштүрүүчү типтер
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: ар бир алыскы процесске тиешелүү `UInt32` функция ID константалары
