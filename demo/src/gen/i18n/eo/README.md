# demo/app/gen

Glupako por la distribuo de RPC-rutoj kaj la enkodado/dekodado de parametroj, aŭtomate generita per [hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) por la ekzempla aplikaĵo; ne redaktu ĝin permane.

Resumas ĉiujn publikajn asinkronajn funkciojn en [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) kaj [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), kaj provizas stabilajn numerajn konstantojn de funkcio-ID-oj, servofinpunktajn adaptantojn kaj unuklakan montadon.

## Regeneri

Post la modifo de la interfacaĵaj difinoj sub `demo/app/api`, rulu la kodgenerilon por ĝisdatigi ĉi tiun pakon kaj la antaŭendajn deklarojn:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## Eksporti interfacojn

- `mount(router, cfg?)`: montas la rutojn `PUT /todo` kaj `PUT /probe` al `@srv.Router` kaj revenas la ruton
- `todo_service(cfg?)` / `probe_service(cfg?)`: konstruas respektive la `@core.RpcService`-instancojn por la korespondaj grupoj
- `TodoHandler` / `ProbeHandler`: statikaj distribuintaj tipoj, kiuj efikas `@core.RpcHandler`
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: `UInt32`-konstantoj de funkcio-ID-oj por la respektivaj malproksimaj proceduroj
