# hix/captcha/vk

ផ្នែកខាងក្រោយសម្រាប់ផ្ទុកគ្រាប់ពូជកូដបញ្ជាក់ការចុចដែលគ្មានស្ថានភាព ដោយផ្អែកលើ Redis / Valkey។

អនុវត្តលក្ខណៈ `Store` របស់ [captcha](https://github.com/anydb-run/api/tree/main/captcha) ដោយសរសេរគ្រាប់ពូជទម្រង់ហេក្សាដែលបានចេញប្រើជាគន្លឹះមាន TTL ទៅក្នុង Valkey ឬ Redis ហើយអនុវត្តការលុបបែបអាតូមិកពេលផ្ទៀងផ្ទាត់ ដើម្បីទប់ស្កាត់ការលេងឡើងវិញ។ ស័ក្តិសមសម្រាប់សេវាដែលមានអ៊ីនស្តង់ច្រើន និងការដាក់ឱ្យប្រើប្រាស់គ្មានស្ថានភាពលើ Cloudflare Workers។

មើល [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha) សម្រាប់មីដលវែរកូដបញ្ជាក់ និងការបង្កប់ពិធីការខ្សែ ហើយមើល [vk](https://github.com/anydb-run/api/tree/main/vk) សម្រាប់ក្លាយ៉ង Valkey។

## ឧទាហរណ៍ប្រើប្រាស់

នាំចូលក្នុង `moon.pkg`៖

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

បញ្ជូនអ៊ីនស្តង់ក្លាយ៉ងណាមួយដែលអនុវត្ត `@vk_client.Executor` ដើម្បីបង្កើតផ្ទុក និងភ្ជាប់ទៅសេវាកូដបញ្ជាក់៖

```moonbit
// បង្កើតផ្ទុកដោយប្រើក្លាយ៉ង Valkey ឬ Peer (ប្រូហ្វិកគន្លឹះស្តង់ដារគឺ "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## ការពិពណ៌នាអន្តរកម្ម

- `VkCaptchaStore(exec, prefix?)`៖ បង្កើតផ្ទុកកូដបញ្ជាក់ដែលផ្អែកលើ `@vk_client.Executor` ដោយមានប្រូហ្វិកគន្លឹះស្តង់ដារ `"cap:"`
- `Store::put(seed, ttl_s~)`៖ អនុវត្ត `SET <prefix><hex_seed> 1 EX <ttl_s>` ដើម្បីសរសេរគ្រាប់ពូជដែលរង់ចាំផ្ទៀងផ្ទាត់
- `Store::del(seed)`៖ អនុវត្ត `DEL <prefix><hex_seed>` ដើម្បីប្រើគ្រាប់ពូជ ហើយត្រឡប់តម្លៃថាវាមានឬអត់។ កំហុសការផ្ទេរឬកំហុសពិធីការនៅកម្រិតទាបទាំងអស់ត្រូវបានបម្លែងទៅជា `StoreError` ដូចគ្នា
