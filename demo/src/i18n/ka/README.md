# demo/app

მრავალმიზნობრივი სრული სტეკის საცდელი აპლიკაციის ძირითადი მარშრუტიზაციის პაკეტი, რომელიც მხარს უჭერს Native-ისა და Cloudflare Workers-ის გარემოებში შესრულებას.

ერთიანად აერთიანებს კოდის გენერატორით შექმნილ `/todo` და `/probe` RPC სერვისებს, ჯანმრთელობის შემოწმების `/health` ენდპოინტს, დაწკაპუნებითი CAPTCHA-ს, მოწყობილობის Cookie-ებს, მოთხოვნის სხეულის ზღვრის კონტროლს, CORS-ს, ნამდვილი IP-ის განსაზღვრასა და ლინკის ლოგირების მიდლვერებს.

საცდელი ინტერფეისის განსაზღვრებები ნახეთ [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) და [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) მისამართებზე, ხოლო გენერირებული კოდი — [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen) მისამართზე.

## გამოყენების მაგალითი

`moon.pkg` ფაილში შემოიტანეთ:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

ააგეთ მარშრუტიზაციის სერვისი და მიამაგროთ მასპინძელ HTTP სერვერს:

```moonbit
// სერვისის ინსტანსის ასაგებად გამოიყენეთ CAPTCHA-ს დეფოლტური მეხსიერების საცავი
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// ან ნაჩვენები გადასცით CAPTCHA-ს მორგებული საცავი (მაგალითად, @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

გაუშვით სრულმასშტაბიანი ინტეგრაციული ტესტირება ჯანმრთელობის შემოწმების, CAPTCHA-ს, პაკეტური RPC-ის, ნაკადური გაშვებისა და სადიაგნოსტიკო ინტერფეისის შესამოწმებლად:

```bash
moon test demo/app
```

## ინტერფეისების აღწერა

- `DEFAULT_BODY_LIMIT`: მოთხოვნის სხეულის დეფოლტური ბაიტების ზედა ზღვარი, რომელიც მუდმივად 1 MiB-ია
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: მეხსიერებაში CAPTCHA-ს საცავის გამოყენებით აგებს სრულ `@srv.Service`-ს; თუ კანონიერი სიგრძის მარილი არ არის მოწოდებული, მას ავტომატურად შემთხვევითად აწარმოებს
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: ნებისმიერი `@captcha.Store`-ის განხორციელების მქონე საცავის ბექენდის გამოყენებით აგებს მარშრუტიზაციის სერვისს და თანმიმდევრობით ამაგრებს ჯანმრთელობის შემოწმებას, გენერირებულ RPC მარშრუტებს, აგრეთვე `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp` და `TraceLog` მიდლვერებს
- `reset_demo_state()`: აბრუნებს საცდელი მეხსიერების დავალებათა საცავის მდგომარეობას საწყის მდგომარეობაში (ტესტირების იზოლაციისთვის)
