# hix/captcha

មេដាយវែរកូដបញ្ជាក់តាមការចុច និងការបង្កប់ពិធីការបណ្តាញ សម្រាប់ម៉ាស៊ីនមេ RPC `hix`។

បន្ទាប់ពីភ្ជាប់មេដាយវែរមាគ៌ា HTTP វានឹងដោះស្រាយការផ្ញើសំណួរតាម `POST /captcha` ដោយស្វ័យប្រវត្តិ ហើយនៅពេលអនុគមន៍ដំណើរការ RPC ហៅ `extract_captcha` វានឹងបកស្រាយកូអរដោនេចុចរបស់អ្នកប្រើពីបន្ទុកពង្រីកនៃសំណើក្រុម ហៅមេកានិចផ្ទៀងផ្ទាត់កម្រិតទាប ហើយបើបរាជ័យឬខ្វះ វានឹងផ្ញើសំណួរថ្មី និងស៊ុមស្ថានភាព `Captcha` ដោយស្វ័យប្រវត្តិ។

មេកានិចកូដបញ្ជាក់ភាគល្អិតកម្រិតទាប មើល [captcha](https://github.com/anydb-run/api/tree/main/captcha) ហើយការផ្ទុកគ្រាប់ដែលមិនរក្សាស្ថានភាពដោយផ្អែកលើ Valkey/Redis មើល [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk)។

## ឧទាហរណ៍ប្រើប្រាស់

នាំចូលក្នុង `moon.pkg`៖

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

ភ្ជាប់មេដាយវែរកូដបញ្ជាក់ និងដកស្រង់ផ្ទៀងផ្ទាត់នៅចំណុចចូល RPC ដែលត្រូវការការការពារ៖

```moonbit
// ចាប់ផ្តើមអ៊ីនស្តង់ស៍កូដបញ្ជាក់កម្រិតទាប និងភ្ជាប់មេដាយវែរ (ស្តាប់ `POST /captcha` ជាលំនាំដើម)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// ហៅឧបករណ៍ដកស្រង់នៅខាងក្នុងចំណុចចូល RPC ដែលត្រូវការការផ្ទៀងផ្ទាត់មនុស្ស-ម៉ាស៊ីន
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## ពិពណ៌នាអំពីចំណុចចូល

### មេដាយវែរ និងឧបករណ៍ដកស្រង់

- `DEFAULT_CAPTCHA_PATH`៖ មាគ៌ាបង្កើតបញ្ហាជាលំនាំដើម `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`៖ ទំហំបៃតអតិបរមាដែលអនុញ្ញាតសម្រាប់បន្ទុកពង្រីកនៃចម្លើយចុច
- `CaptchaLayer(cap, path?)`៖ អនុវត្ត `@srv.Layer` រារាំង `POST <path>` តបត្រឡប់បញ្ហាដែលកូដជា `icode` ព្រមទាំងកំណត់ `Cache-Control: no-store` ហើយក្នុងពេលដំណាលគ្នា បញ្ចូលខាងក្រោយសម្រាប់ផ្ទៀងផ្ទាត់ទៅ RPC ដែលនៅខាងក្រោម
- `Captcha()`៖ ប្រភេទសម្គាល់ថាកូដបញ្ជាក់បានឆ្លងផុត
- `extract_captcha(ctx)`៖ បកស្រាយចម្លើយចុចពី `ctx.captcha_answer()` ហើយផ្ទៀងផ្ទាត់វា (ផ្ទៀងផ្ទាត់តែមួយដងសម្រាប់ក្នុងក្រុមតែមួយ)។ បើខ្វះឬផ្ទៀងផ្ទាត់បរាជ័យ វានឹងបង្កើតបញ្ហាថ្មី និងបញ្ចេញ `Status(Captcha, ...)` ដែលមានបន្ទុកកូដ

### ជំនួយសម្រាប់ពិធីការបណ្តាញ និងការកូដ

- `Seed16(bytes)` / `Seed16::try_new(bytes)`៖ ប្រភេទវេចខ្ចប់សម្រាប់គ្រាប់កូដបញ្ជាក់ដែលមានទំហំថេរ 16 បៃត
- `WireKind` / `WireRound` / `WireChallenge`៖ រចនាសម្ព័ន្ធពិធីការបណ្តាញសម្រាប់បញ្ហាដែលស្របគ្នានឹង `Captcha.hix` នៅខាងមុខ គាំទ្រ `icode_encode()` និង `icode_decode(bytes, limit?)`
- `ClickAnswer`៖ រចនាសម្ព័ន្ធចម្លើយដែលខាងមុខផ្ញើមក រួមមាន `seed` និងអារេកូអរដោនេ `clicks`
- `encode_challenge(ch)`៖ បម្លែង `@captcha.Challenge` ទៅជា `WireChallenge` ហើយកូដវាជាបៃត
- `decode_click_answer(bytes)`៖ បកស្រាយចម្លើយពីអតិថិជន និងតបត្រឡប់ `(seed, Array[@captcha.Click])`
