# hix/cookie/psl

ការបកស្រាយដែនដែលអាចចុះឈ្មោះបាន និងការពង្រីកយុទ្ធសាស្ត្រដែន Cookie ដោយផ្អែកលើបញ្ជីផ្នែកបន្ថែមសាធារណៈ។

ដោយផ្អែកលើស្ថានប័នច្បាប់ក្នុងខ្លួន វាដកផ្នែកបន្ថែមសាធារណៈច្រើនកម្រិតចេញ និងផ្ទៀងផ្ទាត់ព័ត៌មានប៉ោត និងតួអក្សរមិនត្រឹមត្រូវ ដើម្បីផ្តល់យុទ្ធសាស្ត្រ `CookieDomain` សម្រាប់ចែករំលែក Cookie ដោយស្វ័យប្រវត្តិឆ្លងកាត់ដែនរងនៅក្នុង [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie)។

## ឧទាហរណ៍ប្រើប្រាស់

នាំចូលក្នុង `moon.pkg`៖

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

ដកដែនដែលអាចចុះឈ្មោះបានពីសំណើដោយស្វ័យប្រវត្តិ និងចែករំលែក Cookie របស់ឧបករណ៍៖

```moonbit
// កំណត់ Cookie Domain របស់ api.example.com.cn ជា example.com.cn ដោយស្វ័យប្រវត្តិ
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// បកស្រាយ និងផ្ទៀងផ្ទាត់ដែនដែលអាចចុះឈ្មោះបានដោយឡែក
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## ការពិពណ៌នាអំពីអ៊ីនធឺហ្វេស

- `auto_tld()`៖ បង្ហាញយុទ្ធសាស្ត្រ `@cookie.CookieDomain` ដែលគណនា eTLD+1 របស់ដែនដែលអាចចុះឈ្មោះបានដោយឌីណាមិកតាមដែននៃសំណើ ប្រសិនបើជួបដែនមានតែមួយផ្នែក អាសយដ្ឋាន IP ឬផ្នែកបន្ថែមសាធារណៈសុទ្ធ វានឹងបត់ត្រឡប់ទៅជា Host-Only
- `fixed(domain)`៖ ផ្ទៀងផ្ទាត់ថាតើតម្លៃបញ្ចូលជាដែនដែលអាចចុះឈ្មោះបានដែលស្របច្បាប់ និងមិនមែនជាផ្នែកបន្ថែមសាធារណៈឬអត់ ប្រសិនបើផ្ទៀងផ្ទាត់ជោគជ័យ វានឹងបង្កើត `@cookie.CookieDomain` ថេរ បើមិនដូច្នោះទេ វានឹងបញ្ចេញ `@cookie.CookieError::BadDomain`
- `registrable_domain(host)`៖ បកស្រាយ eTLD+1 ដែលត្រូវនឹងឈ្មោះម៉ាស៊ីនដែលត្រូវបានធ្វើឱ្យស្តង់ដារ (ដកព័ត៌មានប៉ោត ចំណុចនៅចុង និងបម្លែងទៅជាអក្សរតូច) ប្រសិនបើតម្លៃបញ្ចូលជា IP, localhost, ផ្នែកបន្ថែមសាធារណៈសុទ្ធ ឬមានកំហុសផ្នែកវេយ្យាករណ៍ វានឹងបង្ហាញ `None`
