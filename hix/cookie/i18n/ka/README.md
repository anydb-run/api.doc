# hix/cookie

უსტატუსო მოწყვეტი Cookie-ის (ნაგულისხმევი სახელი `i`) გამოსაცემი, ავტომატური განახლებით და ასინქრონული მომხმარებლის იდენტიფიკაციის ამოღებით შუალედური კომპონენტი.

თითოეული მოწყვეტი იდენტიფიკატორი 16 ბაითის კრიპტოგრაფიული შემთხვევითობისა და 3 ბაითის გამოსაცემი დღეების კოდირებით 26 სიმბოლორიან base64url მწკრივად იქმნება. პირველი მომზადებისას ავტომატურად იგზავნება `HttpOnly` გრძელი ვადის Cookie; განახლების ინტერვალის მიღწევის შემდეგ ის ავტომატურად განახლდება, ასევე მხარდაჭერილია მომხმარებლის სესის ID-ის საჭიროებისამებრ ჩასვლა.

თუ საჭიროა საჯარო სუფიქსების სიაზე დაფუძნებული რეგისტრირებადი დომენის eTLD+1-ის ავტომატური ამოღება ქვედომენებს შორის Cookie-ის გასაზიარებლად, შეაერთეთ [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl).

## გამოყენების მაგალითი

ჩასვლა `moon.pkg`-ში:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

შუალედური კომპონენტის კონფიგურაცია და მოწყვეტი და მომხმარებლის იდენტიფიკაციის ამოღება RPC-ის მუშაობის ფუნქციაში:

```moonbit
// მომხმარებლის იდენტიფიკაციის შემოწმების კოლბეკით შუალედური კომპონენტის აგება
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // დაბრუნებული 0UL ნიშნავს სტუმარს, არანულო — შემოსული მომხმარებლის ID
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// RPC-ის მუშაობის ფუნქციაში საჭიროებისამებრ ამოღება (ისვე პარტიაში შედეგები ავტომატურად კეშირდება)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## ინტერფეისის აღწერა

### შუალედური კომპონენტი და დომენის პოლიტიკა

- `CookieI()`: ნაგულისხმევი მოწყვეტი Cookie-ის შუალედური კომპონენტის აგება (სახელი `"i"`, მხოლოდ მიმდებარე დომენი, ნაგულისხმევი 12-დღიანი განახლება)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: ასინქრონული მომხმარებლის იდენტიფიკაციის ამოხსნის კოლბეკის აგება და მიმაგრება, მეორე დამატებით იღებს `@srv.Request`
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: Cookie-ის სახელის, დომენის პოლიტიკის, `Secure` ატრიბუტისა და `X-Forwarded-Host`-ის ნდობის კონფიგურაცია
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: განახლების ინტერვალისა და საათის წყაროს დაყენება
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: არსებულ ინსტანციაზე ასინქრონული მომხმარებლის იდენტიფიკაციის ამომხსნელის დაყენება ან ჩანაცვლება
- `CookieI::wrap(next)`: `@srv.Layer`-ის რეალიზაცია, მოწყვეტი იდენტიფიკატორისა და შემოწმების კოლბეკის შეყვანა მოთხოვნის მახასიათებლებში და საჭიროებისამებრ `Set-Cookie`-ში ჩაწერა
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: Host-Only, ფიქსირებული დომენის ან სპეციალური განხილვის `Domain` პოლიტიკის განსაზღვრა

### იდენტიფიკაციის ამოღება და მონაცემების ტიპები

- `extract_device(ctx)`: მიმდებარე პარტიის `DeviceId`-ის ამოღება; თუ შუალედური კომპონენტი მიმაგრებული არ არის, ახალი იდენტიფიკატორი დროებითი მიზნებისთვის იქმნება
- `extract_guest_uid(ctx)`: კონფიგურირებული შემოწმების კოლბეკის გამოძახებით `GuestUid`-ის ამოღება (შემოსვლის გარეშე — `0`); პარტიის კეში `extract_uid`-სთან იზიარებს
- `extract_uid(ctx)`: შემოსული მომხმარებლის `Uid`-ის ამოღება; თუ შემოწმება დააბრუნებს `0`, გაიწევს `NeedSignin` სტატუსის შეცდომას
- `DeviceId`: უზრუნველყოფს `to_bytes()`, `to_base64()` (22 სიმბოლორიანი მარშრუტის კლავიში), `is_new()` და `is_renewed()`
- `Uid` / `GuestUid`: მომხმარებლის იდენტიფიკაციის დაფარული ტიპი, `UInt64` იდენტიფიკატორი `val()`-ით მიიღება
- `CookieError`: კონფიგურაციის შემოწმების შეცდომა, მოიცავს `BadDomain`, `BadName` და `message()`

### კოდირება და მუდმივების დახმარება

- `b64url_encode(data)` / `b64url_decode(str)`: შევსების გარეშე base64url კოდირება და დეკოდირება
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`: დომენის ნორმალიზაციისა და სინტაქსის შემოწმების დახმარებითი ფუნქციები
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`: Cookie-ის ნაგულისხმევი სახელი, ნაგულისხმევი განახლების წამები, მოწყვეტი იდენტიფიკატორის ბაითების რაოდენობა და ვადიუბის ზედა ზღვრის მუდმივები
