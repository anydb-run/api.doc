# demo/app

កញ្ចប់បំពង់ផ្លូវស្នូលសម្រាប់កម្មវិធីឧទាហរណ៍ full-stack ឆ្លងគោលដៅ ដែលគាំទ្រការដំណើរការទាំង Native និង Cloudflare Workers។

រួមបញ្ចូលសេវា RPC `/todo` និង `/probe` ដែលបង្កើតដោយឧបករណ៍បង្កើតកូដ, ចំណុចបញ្ចប់ត្រួតពិនិត្យសុខភាព `/health`, CAPTCHA ចុច, Cookie ឧបករណ៍, ការកំណត់ដែនកំណត់ខ្លួនសំណើ, CORS, ការវិភាគ IP ពិត និង middleware កំណត់ហេតុ trace។

ការកំណត់អ៊ីនធឺហ្វេសឧទាហរណ៍ សូមមើល [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) និង [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) ហើយកូដដែលបានបង្កើត សូមមើល [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen)។

## ឧទាហរណ៍ប្រើប្រាស់

នាំចូលក្នុង `moon.pkg`៖

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

បង្កើតសេវាផ្លូវ និងភ្ជាប់ទៅម៉ាស៊ីនមេ HTTP ម្ចាស់ផ្ទះ៖

```moonbit
// បង្កើតឧទាហរណ៍សេវាដោយប្រើការផ្ទុក CAPTCHA ក្នុងអង្គចងចាំខ្លួនស្ទើរ
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// ឬបញ្ជូនការផ្ទុក CAPTCHA ផ្ទាល់ខ្លួនដោយច្បាស់ (ឧទាហរណ៍ @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

ដំណើរការតេស្តបញ្ចូលគ្នាពេញលេញ ដើម្បីផ្ទៀងផ្ទាត់ការត្រួតពិនិត្យសុខភាព, CAPTCHA, RPC កញ្ចប់, ការផ្ញើស្ទ្រីម និងអ៊ីនធឺហ្វេស probe៖

```bash
moon test demo/app
```

## ការពិពណ៌នាអ៊ីនធឺហ្វេស

- `DEFAULT_BODY_LIMIT`៖ ដែនកំណត់អតិបរមា bytes ខ្លួនសំណើខ្លួនស្ទើរ ដែលកំណត់ថេរនៅ 1 MiB
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`៖ បង្កើត `@srv.Service` ពេញលេញដោយប្រើការផ្ទុក CAPTCHA ក្នុងអង្គចងចាំ ហើយបើមិនបានផ្តល់តម្លៃ salt ដែលមានប្រវែងស្របលក្ខណៈវិនិច្ឆ័យទេ នឹងបង្កើតតម្លៃ salt ដោយចៃដន្យដោយស្វ័យប្រវត្តិ
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`៖ បង្កើតសេវាផ្លូវដោយប្រើខាងក្រោយផ្ទុកណាមួយដែលអនុវត្ត `@captcha.Store` ហើយភ្ជាប់តាមលំដាប់នូវការត្រួតពិនិត្យសុខភាព, ផ្លូវ RPC ដែលបានបង្កើត ព្រមទាំង `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp` និង `TraceLog`
- `reset_demo_state()`៖ កំណត់ស្ថានភាពផ្ទុក To-do ក្នុងអង្គចងចាំរបស់ឧទាហរណ៍ឡើងវិញ (សម្រាប់បំបែកតេស្ត)
