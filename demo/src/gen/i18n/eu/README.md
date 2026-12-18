# demo/app/gen

[hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) bidez adibideko aplikaziorako automatikoki sortutako RPC bideratze-banaketa eta parametroen kodetze-deskodetze lotura-paketea; ez editatu eskuz.

[demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) eta [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) direktorioetako funtzio asinkrono publiko guztiak bildu, funtzio-ID zenbatsko konstante egonkorrak, zerbitzariaren mutur-egokigailuak eta muntaketa-funtzio bakarraren bidez muntatzeko aukera eskainiz.

## Berriz sortu

`demo/app/api` azpiko interfaze-definizioak aldatu ondoren, exekutatu kode-sortzailea pakete hau eta aurrealdeko deklarazioak freskatzeko:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## Esportatu interfazea

- `mount(router, cfg?)`: `PUT /todo` eta `PUT /probe` bideratzeak `@srv.Router`-ean muntatu, eta bideratzailea itzuli.
- `todo_service(cfg?)` / `probe_service(cfg?)`: eraiki, hurrenez hurren, dagokien taldeko `@core.RpcService` instantziak.
- `TodoHandler` / `ProbeHandler`: `@core.RpcHandler`-en banaketa-estatico motak.
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: urruneko prozedura bakoitzari dagokion `UInt32` funtzio-ID konstanteak.
