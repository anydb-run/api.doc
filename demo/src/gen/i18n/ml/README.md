# demo/app/gen

[hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) ഉപയോഗിച്ച് ഉദാഹരണ ആപ്പിനായി സ്വയമേവ ജനറേറ്റ് ചെയ്ത RPC റൂട്ട് ഡിസ്പാച്ചും പാരാമീറ്റർ എൻകോഡിംഗ്/ഡീകോഡിംഗ് ഗ്ലൂ പാക്കേജാണിത്; കൈകൊണ്ട് എഡിറ്റ് ചെയ്യരുത്.

[demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo), [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) എന്നിവയിലെ എല്ലാ പബ്ലിക് അസിങ്ക് ഫൺഷനുകളും സംഗ്രഹിച്ച്, സ്ഥിരതയുള്ള ഡിജിറ്റൽ ഫൺഷൻ ID കോൺസ്റ്റന്റുകളും സർവർ എൻഡ്‌പോയിന്റ് അഡാപ്റ്ററുകളും ഒറ്റ-ക്ലിക്ക് മൗണ്ട് ഫൺഷനുകളും നൽകുന്നു.

## പുനഃസൃഷ്ടിക്കുക

`demo/app/api`-യിലെ ഇന്റർഫേസ് നിർവചനങ്ങൾ മാറ്റിയശേഷം, ഈ പാക്കേജും ഫ്രണ്ട്‌എൻഡ് ഡിക്ലറേഷനുകളും അപ്ഡേറ്റ് ചെയ്യാൻ കോഡ് ജനറേറ്റർ റണ്ണാക്കുക:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## ഇന്റർഫേസ് എക്സ്പോർട്ട് ചെയ്യുക

- `mount(router, cfg?)`: `PUT /todo`, `PUT /probe` റൂട്ടുകൾ `@srv.Router`-ലേക്ക് മൗണ്ട് ചെയ്ത് റൂട്ടർ തിരികെ നൽകുന്നു
- `todo_service(cfg?)` / `probe_service(cfg?)`: യഥാക്രമം അനുബന്ധ ഗ്രൂപ്പുകളുടെ `@core.RpcService` ഇൻസ്റ്റൻസുകൾ നിർമിക്കുന്നു
- `TodoHandler` / `ProbeHandler`: `@core.RpcHandler` നടപ്പിലാക്കുന്ന സ്റ്റാറ്റിക് ഡിസ്പാച്ചർ ടൈപ്പുകൾ
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: ഓരോ റിമോട്ട് പ്രൊസീജറിനും അനുബന്ധമായ `UInt32` ഫൺഷൻ ID കോൺസ്റ്റന്റുകൾ
