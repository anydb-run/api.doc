# hix/cookie/psl

საჯარო სუფიქსების სიაზე დაფუძნებული რეგისტრაციადი დომენების განსაზღვრა და Cookie-ის დომენის პოლიტიკის გაფართოება.

ჩაშენებული წესების ბაზის საფუძველზე ამოიღებს მრავალდონიან საჯარო სუფიქსებს და ამოწმებს პორტებსა და არაკანონიერ სიმბოლოებს, რითაც [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie)-ს სთავაზობს `CookieDomain` პოლიტიკას ქვედომენებს შორის Cookie-ის ავტომატური გაზიარებისთვის.

## გამოყენების მაგალითი

`moon.pkg`-ში შემოიტანეთ:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

ავტომატურად ამოიღეთ მოთხოვნის რეგისტრაციადი დომენი და გააზიარეთ მოწყობილობის Cookie:

```moonbit
// ავტომატურად დააყენეთ api.example.com.cn-ის Cookie Domain-ად example.com.cn
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// ცალკე განსაზღვრეთ და შეამოწმეთ რეგისტრაციადი დომენი
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## ინტერფეისის აღწერა

- `auto_tld()`：აბრუნებს `@cookie.CookieDomain` პოლიტიკას, რომელიც მოთხოვნის დომენის მიხედვით დინამიკურად ითვლის რეგისტრაციად დომენს eTLD+1-ს; ერთტეგიანი დომენის, IP-ის ან მხოლოდ საჯარო სუფიქსის შემთხვევაში უკან ბრუნდება Host-Only რეჟიმზე
- `fixed(domain)`：ამოწმებს, არის თუ არა შეყვანილი მნიშვნელობა კანონიერი და არასაჯარო სუფიქსიანი რეგისტრაციადი დომენი; წარმატებისას ქმნის ფიქსირებულ `@cookie.CookieDomain`-ს, წინააღმდეგ შემთხვევაში აგდებს `@cookie.CookieError::BadDomain`-ს
- `registrable_domain(host)`：განსაზღვრავს ნორმალიზებული ჰოსტის (პორტისა და ბოლო წერტილის მოცილებითა და პატარა ასოებად გარდაქმნით) შესაბამის eTLD+1-ს; თუ შეყვანილი მნიშვნელობა არის IP, localhost, მხოლოდ საჯარო სუფიქსი ან სინტაქსურად არაკანონიერია, აბრუნებს `None`-ს
