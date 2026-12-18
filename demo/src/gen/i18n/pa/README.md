# demo/app/gen

[hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) ਵੱਲੋਂ ਉਦਾਹਰਨ ਐਪਲੀਕੇਸ਼ਨ ਲਈ ਆਪਣੇ ਆਪ ਜਨਰੇਟ ਕੀਤਾ RPC ਰੂਟ ਡਿਸਟ੍ਰੀਬਿਊਸ਼ਨ ਅਤੇ ਪੈਰਾਮੀਟਰ ਐਨਕੋਡ/ਡੀਕੋਡ ਗਲੂ ਪੈਕੇਜ, ਕਿਰਪਾ ਕਰਕੇ ਇਸਨੂੰ ਹੱਥੀਂ ਸੰਪਾਦਿਤ ਨਾ ਕਰੋ।

[demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) ਅਤੇ [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) ਵਿੱਚ ਸਾਰੇ ਜਨਤਕ ਅਸਿੰਕਰਨਸ ਫੰਕਸ਼ਨਾਂ ਨੂੰ ਸੰਗ੍ਰਹਿਤ ਕਰਦਾ ਹੈ, ਸਥਿਰ ਡਿਜ਼ਿਟਲ ਫੰਕਸ਼ਨ ID ਕਾਨਸਟੈਂਟ, ਸਰਵਰ-ਸਾਈਡ ਐਂਡਪੁਆਇੰਟ ਐਡੈਪਟਰ ਅਤੇ ਇੱਕ-ਕਲਿੱਕ ਮਾਊਂਟ ਫੰਕਸ਼ਨ ਪ੍ਰਦਾਨ ਕਰਦਾ ਹੈ।

## ਮੁੜ ਜਨਰੇਟ ਕਰੋ

`demo/app/api` ਅਧੀਨ ਇੰਟਰਫੇਸ ਪਰਿਭਾਸ਼ਾਵਾਂ ਨੂੰ ਬਦਲਣ ਤੋਂ ਬਾਅਦ, ਕੋਡ ਜਨਰੇਟਰ ਚਲਾ ਕੇ ਇਸ ਪੈਕੇਜ ਅਤੇ ਫਰੰਟ-ਐਂਡ ਡੀਕਲਰੇਸ਼ਨਾਂ ਨੂੰ ਰਿਫਰੈਸ਼ ਕਰੋ:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## ਇੰਟਰਫੇਸ ਐਕਸਪੋਰਟ ਕਰੋ

- `mount(router, cfg?)`：`PUT /todo` ਅਤੇ `PUT /probe` ਰੂਟਾਂ ਨੂੰ `@srv.Router` ਉੱਤੇ ਮਾਊਂਟ ਕਰਦਾ ਹੈ ਅਤੇ ਰਾਊਟਰ ਵਾਪਸ ਕਰਦਾ ਹੈ
- `todo_service(cfg?)` / `probe_service(cfg?)`：ਕ੍ਰਮਵਾਰ ਸੰਬੰਧਿਤ ਗਰੁੱਪਾਂ ਲਈ `@core.RpcService` ਇੰਸਟੈਂਸ ਬਣਾਉਂਦੇ ਹਨ
- `TodoHandler` / `ProbeHandler`：`@core.RpcHandler` ਦੇ ਸਟੈਟਿਕ ਡਿਸਪੈਚਰ ਟਾਈਪਾਂ ਨੂੰ ਲਾਗੂ ਕਰਦੇ ਹਨ
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`：ਹਰੇਕ ਰਿਮੋਟ ਪ੍ਰਕਿਰਿਆ ਲਈ `UInt32` ਫੰਕਸ਼ਨ ID ਕਾਨਸਟੈਂਟ
