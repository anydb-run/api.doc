# demo/app/gen

Սա [hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen)-ի կողմից օրինակ կիրառության համար ավտոմատ ստեղծված RPC ուղղորդման բաշխման և պարամետրերի կոդավորման/վերծանման օժանդակ փաթեթն է․ խնդրում ենք ձեռքով չխմբագրել։

Ամփոփում է [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) և [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) փաթեթների բոլոր հրապարակված ասինխրոն ֆունկցիաները՝ ապահովելով ֆունկցիաների կայուն թվային ID հաստատուններ, սերվերային կետերի ադապտերներ և ֆունկցիաների մեկ սեղմումով կցման հնարավորություն։

## Վերաստեղծել

Խմբագրելուց հետո `demo/app/api`-ի ինտերֆեյսի սահմանումները գործարկեք կոդի գեներատորը՝ այս փաթեթն ու ֆրոնտենդի հայտարարությունները թարմացնելու համար․

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## Արտածել ինտերֆեյսները

- `mount(router, cfg?)`․ կցում է `PUT /todo` և `PUT /probe` ուղղորդումները `@srv.Router`-ին և վերադարձնում ուղղորդիչը
- `todo_service(cfg?)` / `probe_service(cfg?)`․ համապատասխանաբար ստեղծում են համապատասխան խմբերի `@core.RpcService` օրինակները
- `TodoHandler` / `ProbeHandler`․ իրականացնում են `@core.RpcHandler`-ի ստատիկ բաշխիչ տիպերը
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`․ հեռակա գործընթացների համապատասխան `UInt32` ֆունկցիայի ID հաստատունները
