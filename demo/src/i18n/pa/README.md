# demo/app

ਡਾਅ-ਟਾਰਗੇਟ ਫੁੱਲ-ਸਟੈਕ ਉਦਾਹਰਨ ਐਪਲੀਕੇਸ਼ਨ ਦਾ ਮੁੱਖ ਰੂਟਿੰਗ ਐਸੈਂਬਲੀ ਪੈਕੇਜ, ਜੋ Native ਅਤੇ Cloudflare Workers 'ਤੇ ਚੱਲਣ ਦਾ ਸਮਰਥਨ ਕਰਦਾ ਹੈ।

ਕੋਡ ਜਨਰੇਟਰ ਵੱਲੋਂ ਤਿਆਰ ਕੀਤੇ `/todo` ਅਤੇ `/probe` RPC ਸਰਵਿਸਾਂ, ਹੈਲਥ-ਚੈੱਕ ਐਂਡਪੁਆਇੰਟ `/health`, ਕਲਿੱਕ ਕੈਪਚਾ, ਡਿਵਾਈਸ Cookie, ਰਿਕਵੇਸਟ ਬਾਡੀ ਲਿਮਿਟਿੰਗ, CORS, ਅਸਲ IP ਪਾਰਸਿੰਗ ਅਤੇ ਲਿੰਕ ਲੌਗਿੰਗ ਮਿਡਲਵੇਅਰ ਨੂੰ ਇਕੱਠਾ ਕਰਦਾ ਹੈ।

ਉਦਾਹਰਨ ਇੰਟਰਫੇਸ਼ ਡਿਫ਼ਿਨੀਸ਼ਨਾਂ [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) ਅਤੇ [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) ਵਿੱਚ ਹਨ; ਜਨਰੇਟ ਕੀਤਾ ਕੋਡ [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen) ਵਿੱਚ ਵੇਖੋ।

## ਵਰਤੋਂ ਦੀ ਉਦਾਹਰਨ

`moon.pkg` ਵਿੱਚ ਇੰਪੋਰਟ ਕਰੋ:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

ਰੂਟਿੰਗ ਸਰਵਿਸ ਬਣਾਓ ਅਤੇ ਹੋਸਟ HTTP ਸਰਵਰ ਨਾਲ ਮਾਊਂਟ ਕਰੋ:

```moonbit
// ਡਿਫਾਲਟ ਮੈਮੋਰੀ ਕੈਪਚਾ ਸਟੋਰ ਦੀ ਵਰਤੋਂ ਕਰਕੇ ਸਰਵਿਸ ਇੰਸਟੈਂਸ ਬਣਾਓ
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// ਜਾਂ ਕਸਟਮ ਕੈਪਚਾ ਸਟੋਰ ਸਪਸ਼ਟ ਤੌਰ 'ਤੇ ਪਾਸ ਕਰੋ (ਉਦਾਹਰਨ ਲਈ @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

ਫੁੱਲ-ਐਂਡ-ਐਂਡ ਇੰਟੀਗ੍ਰੇਸ਼ਨ ਟੈਸਟ ਚਲਾਓ ਤਾਂ ਜੋ ਹੈਲਥ-ਚੈੱਕ, ਕੈਪਚਾ, ਬੈਚ RPC, ਸਟ੍ਰੀਮਿੰਗ ਪੁਸ਼ ਅਤੇ ਪ੍ਰੋਬ ਇੰਟਰਫੇਸ਼ ਦੀ ਪੁਸ਼ਟੀ ਹੋ ਸਕੇ:

```bash
moon test demo/app
```

## ਇੰਟਰਫੇਸ਼ ਵੇਰਵਾ

- `DEFAULT_BODY_LIMIT`: ਰਿਕਵੇਸਟ ਬਾਡੀ ਦੀ ਡਿਫਾਲਟ ਬਾਈਟ ਸੀਮਾ, ਜੋ ਸਥਿਰ ਤੌਰ 'ਤੇ 1 MiB ਹੈ
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: ਮੈਮੋਰੀ ਕੈਪਚਾ ਸਟੋਰ ਦੀ ਵਰਤੋਂ ਕਰਕੇ ਪੂਰਾ `@srv.Service` ਬਣਾਓ; ਜੇਕਰ ਵੈਧ ਲੰਬਾਈ ਵਾਲਾ ਸਾਲਟ ਨਾ ਦਿੱਤਾ ਜਾਵੇ, ਤਾਂ ਆਪਣੇ ਆਪ ਰੈਂਡਮ ਸਾਲਟ ਜਨਰੇਟ ਹੁੰਦਾ ਹੈ
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: ਕੋਈ ਵੀ `@captcha.Store` ਲਾਗੂ ਕਰਨ ਵਾਲੇ ਸਟੋਰ ਬੈਕਐਂਡ ਦੀ ਵਰਤੋਂ ਕਰਕੇ ਰੂਟਿੰਗ ਸਰਵਿਸ ਬਣਾਓ; ਕ੍ਰਮਵਾਰ ਹੈਲਥ-ਚੈੱਕ, ਜਨਰੇਟ ਕੀਤੇ RPC ਰੂਟ ਅਤੇ `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp`, `TraceLog` ਮਾਊਂਟ ਕਰੋ
- `reset_demo_state()`: ਉਦਾਹਰਨ ਦੇ ਮੈਮੋਰੀ ਵਿੱਚ ਮੌਜੂਦ ਟੂ-ਡੂ ਸਟੋਰ ਦੀ ਸਥਿਤੀ ਰੀਸੈੱਟ ਕਰੋ (ਟੈਸਟ ਆਈਸੋਲੇਸ਼ਨ ਲਈ)
