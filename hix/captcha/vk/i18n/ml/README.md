# hix/captcha/vk

Redis / Valkey അടിസ്ഥാനമാക്കിയുള്ള സ്റ്റേറ്റ്‌ലെസ് ക്ലിക്ക് ക്യാപ്ച വിതരണബീജ സംഭരണ ബാക്കൻഡ്.

[captcha](https://github.com/anydb-run/api/tree/main/captcha)-യിലെ `Store` ട്രെയ്റ്റ് നടപ്പിലാക്കി, ഇതിനകം പുറത്തുവിട്ട ചലഞ്ചുകളുടെ ഹെക്സാഡെസിമൽ വിതരണബീജങ്ങൾ TTL-യുള്ള കീകളായി Valkey-ലോ Redis-ലോ എഴുതുന്നു; പരിശോധനയ്ക്കിടെ റീപ്ലേയ്‌ക്കെതിരെ ആറ്റോമിക ഡിലീഷൻ നടപ്പിലാക്കുന്നു. മൾട്ടി-ഇൻസ്റ്റൻസ് സേവനങ്ങൾക്കും Cloudflare Workers-ലെ സ്റ്റേറ്റ്‌ലെസ് ഡിപ്ലോയ്‌മെന്റുകൾക്കും അനുയോജ്യമാണ്.

ക്യാപ്ച മിഡിൽവെയറും വയർ പ്രോട്ടോക്കോൾ പൊതിവും [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha)-യിൽ; Valkey ക്ലയന്റ് [vk](https://github.com/anydb-run/api/tree/main/vk)-യിൽ.

## ഉപയോഗദൃഷ്ടാന്തം

`moon.pkg`-ൽ ഇംപോർട്ട് ചെയ്യുക:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

`@vk_client.Executor` നടപ്പിലാക്കുന്ന ഏതെങ്കിലും ക്ലയന്റ് ഇൻസ്റ്റൻസ് നൽകി സ്റ്റോർ നിർമിച്ച് ക്യാപ്ച സേവനവുമായി ബന്ധിപ്പിക്കുക:

```moonbit
// Valkey ക്ലയന്റോ Peer ക്ലയന്റോ ഉപയോഗിച്ച് സ്റ്റോർ നിർമിക്കുക (ഡീഫോൾട്ട് കീ പ്രീഫിക്സ് "cap:" ആണ്)
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## ഇന്റർഫേസ് വിശദീകരണം

- `VkCaptchaStore(exec, prefix?)`: `@vk_client.Executor` അടിസ്ഥാനമാക്കിയുള്ള ക്യാപ്ച സ്റ്റോർ നിർമിക്കുന്നു; ഡീഫോൾട്ട് കീ പ്രീഫിക്സ് `"cap:"` ആണ്.
- `Store::put(seed, ttl_s~)`: പരിശോധനയ്ക്കായി നിലനിർത്തേണ്ട വിതരണബീജം എഴുതാൻ `SET <prefix><hex_seed> 1 EX <ttl_s>` നടപ്പിലാക്കുന്നു.
- `Store::del(seed)`: `DEL <prefix><hex_seed>` നടപ്പിലാക്കി വിതരണബീജം ഉപയോഗിച്ചുകളയുകയും അത് നിലവിലുണ്ടായിരുന്നോ എന്ന് തിരികെ നൽകുകയും ചെയ്യുന്നു; അടിസ്ഥാന ട്രാൻസ്മിഷൻ അല്ലെങ്കിൽ പ്രോട്ടോക്കോൾ പിശകുകളെല്ലാം ഏകീകൃതമായി `StoreError` ആയി പരിവർത്തനം ചെയ്യുന്നു.
