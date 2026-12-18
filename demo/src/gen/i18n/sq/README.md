# demo/app/gen

Paketi i lidhjes për shpërndarjen e rrugëtimeve RPC dhe kodimin/dekodimin e parametrave, i gjeneruar automatikisht nga [hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) për aplikacionin shembullor; mos e redaktoni manualisht.

Përmbledh të gjitha funksionet asinkrone publike nga [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) dhe [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), duke ofruar konstante të qëndrueshme të ID-ve numerike të funksioneve, përshtatës të pikave të fundit të serverit dhe funksione montimi me një klikim.

## Ri-gjenerimi

Pas ndryshimit të përkufizimeve të ndërfaqeve nën `demo/app/api`, ekzekutoni gjeneratorin e kodit për të përditësuar këtë paketë dhe deklaratat e frontend-it:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## Ndërfaqet e eksportuara

- `mount(router, cfg?)`: Monton rrugëtimet `PUT /todo` dhe `PUT /probe` te `@srv.Router` dhe kthen router-in
- `todo_service(cfg?)` / `probe_service(cfg?)`: Ndërtojnë përkatësisht instancat e `@core.RpcService` për grupet përkatëse
- `TodoHandler` / `ProbeHandler`: Llojet statike të shpërndarësve që realizojnë `@core.RpcHandler`
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: Konstantet `UInt32` të ID-ve të funksioneve përkatëse të proceseve të largëta
