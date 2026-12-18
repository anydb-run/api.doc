# demo/app

ക്രോസ്-ടാർഗെറ്റ് ഫുൾ-സ്റ്റാക്ക് ഉദാഹരണ ആപ്പിന്റെ കേന്ദ്ര റൂട്ടിംഗ് അസംബ്ലി പാക്കേജ്; Native, Cloudflare Workers എന്നിവയിൽ പ്രവർത്തനം സപ്പോർട്ട് ചെയ്യുന്നു.

കോഡ് ജനറേറ്റർ നൽകുന്ന `/todo`, `/probe` RPC സേവനങ്ങൾ, ആരോഗ്യപരിശോധന എൻഡ്‌പോയിന്റ് `/health`, ക്ലിക്ക് ക്യാപ്ച്ച, ഡിവൈസ് കുക്കികൾ, അഭ്യർഥനാ ശരീര നിർദേശനം, CORS, യഥാർത്ഥ IP വിശകലനം, ട്രേസ് ലോഗ് മിഡിൽവെയർ എന്നിവ സംയോജിപ്പിക്കുന്നു.

ഉദാഹരണ ഇന്റർഫേസ് നിർവചനങ്ങൾ [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo), [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) എന്നിവയിലും, ജനറേറ്റ് ചെയ്ത കോഡ് [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen) എന്നതിലും കാണാം.

## ഉപയോഗ ഉദാഹരണം

`moon.pkg`-ൽ ഇതിനെ ഇമ്പോർട്ട് ചെയ്യുക:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

റൂട്ടിംഗ് സേവനം നിർമ്മിച്ച് ഹോസ്റ്റ് HTTP സെർവറിൽ മൗണ്ട് ചെയ്യുക:

```moonbit
// ഡിഫോൾട്ട് ഇൻ-മെമറി ക്യാപ്ച സ്റ്റോർ ഉപയോഗിച്ച് സേവന ഇൻസ്റ്റൻസ് നിർമ്മിക്കുക
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// അല്ലെങ്കിൽ കസ്റ്റം ക്യാപ്ച സ്റ്റോർ (ഉദാ. @captcha_vk.VkCaptchaStore) വ്യക്തമായി നൽകുക
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

ഹെൽത്ത്ചെക്ക്, ക്യാപ്ച്ച, ബാറ്റ്ച്ച് RPC, സ്ട്രീമിംഗ് പുഷ്, പ്രോബ് എൻഡ്‌പോയിന്റുകൾ എന്നിവ പരിശോധിക്കാൻ ഫുൾ-സ്റ്റാക്ക് ഇന്റഗ്രേഷൻ ടെസ്റ്റുകൾ പ്രവർത്തനം ചെയ്യുക:

```bash
moon test demo/app
```

## ഇന്റർഫേസ് വിശദീകരണം

- `DEFAULT_BODY_LIMIT`: ഡിഫോൾട്ട് അഭ്യർഥനാ ശരീര ബൈറ്റ് പരമാവധി, 1 MiB ആയി സ്ഥിരം
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: ഇൻ-മെമറി ക്യാപ്ച സ്റ്റോർ ഉപയോഗിച്ച് പൂർണ്ണ `@srv.Service` നിർമ്മിക്കുന്നു; സാധുവായ നീളമുള്ള സോൾട്ട് നൽകിയിട്ടില്ലെങ്കിൽ യാദൃശ്ചികമായി സൃഷ്ടിക്കും
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: `@captcha.Store` നടപ്പാക്കുന്ന ഏതെങ്കിലും സ്റ്റോർ ബാക്ക്എൻഡ് ഉപയോഗിച്ച് റൂട്ടിംഗ് സേവനം നിർമ്മിക്കുന്നു; തുടർച്ചയായി ഹെൽത്ത്ചെക്ക്, ജനറേറ്റ് ചെയ്ത RPC റൂട്ടുകൾ, `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp`, `TraceLog` എന്നിവ മൗണ്ട് ചെയ്യുന്നു
- `reset_demo_state()`: ഉദാഹരണത്തിലെ ഇൻ-മെമറി ടു-ഡു സ്റ്റോർ അവസ്ഥ റീസെറ്റ് ചെയ്യുന്നു (ടെസ്റ്റ് ഐസൊലേഷനിന്)
