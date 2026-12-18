# demo/app

Native və Cloudflare Workers platformalarında işləməyi dəstəkləyən, çoxməqsədli tam yığın nümunə tətbiqinin əsas marşrut quraşdırma paketidir.

Kod generatorunun yaradığı `/todo` və `/probe` RPC xidmətlərini, `/health` sağlamlıq yoxlama ucunu, klik CAPTCHA-sını, cihaz Cookie-sini, sorğu gövdəsinin limitləndirilməsini, CORS-u, real IP-nin müəyyənləşdirilməsini və zəncir log vasitəçilərini birləşdirir.

Nümunə interfeys tərifləri [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) və [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) paçalarında, yaradılan kod isə [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen) paçasında göstərilmişdir.

## İstifadə nümunəsi

`moon.pkg` faylına daxil edin:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

Marşrut xidmətini qurun və ana HTTP serverinə bağlayın:

```moonbit
// Xidmət nüsxəsini standart yaddaş CAPTCHA saxlama ilə qurun
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// Və ya xüsusi CAPTCHA saxlama vasitəsini (məsələn, @captcha_vk.VkCaptchaStore) açıq şəkildə ötürün
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

Sağlamlıq yoxlamasını, CAPTCHA-nı, toplu RPC-ni, axınlı göndərişləri və sınaq interfeysini yoxlamaq üçün tam inteqrasiya testini işə salın:

```bash
moon test demo/app
```

## Interfeys izahı

- `DEFAULT_BODY_LIMIT`: Sorğu gövdəsinin standart bayt limiti, sabit şəkildə 1 MiB
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: Yaddaş CAPTCHA saxlama vasitəsindən istifadə edərək tam `@srv.Service` qurur; qanuni uzunluğa uyğun duz dəyəri təqdim edilmədikdə təsadüfi şəkildə yaradır
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: `@captcha.Store` interfeysini həyata keçirən istənilən saxlama arxa planından istifadə edərək marşrut xidməti qurur və ardıcıllıqla sağlamlıq yoxlamasını, yaradılan RPC marşrutlarını və `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp`, `TraceLog` vasitəçilərini bağlayır
- `reset_demo_state()`: Nümunənin yaddaşındakı gördülməli işlər saxlama vəziyyətini sıfırlayır (test təcridi üçün)
