# hix/cookie/psl

Paplašinājums reģistrējama domēna vārda atrisināšanai un Cookie domēna politikai, balstīts uz publiko apakšdomēnu sarakstu.

Balstoties uz iebūvēto noteikumu bāzi, noņem vairāku līmeņu publikos apakšdomēnus un pārbauda portu un nelegālos simbolus, [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) nodrošinot `CookieDomain` politiku automātiskai Cookie kopīgošanai starp apakšdomēniem.

## Lietošanas piemērs

Iekļaujiet `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

Automātiski identificē pieprasījuma reģistrējamo domēnu un kopīgo ierīces Cookie:

```moonbit
// Automātiski iestata api.example.com.cn Cookie Domain kā example.com.cn
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// Atsevišķi atrisina un pārbauda reģistrējamo domēnu
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## Interfeisa apraksts

- `auto_tld()`: atgriež `@cookie.CookieDomain` politiku, kur reģistrējams domēns (eTLD+1) tiek dinamiski aprēķināts pēc pieprasījuma domēna vārda; sastopot viena marķera domēnu, IP vai tīru publiku apakšdomēnu, atgriežas uz Host-Only
- `fixed(domain)`: pārbauda, vai ievadītais ir derīgs reģistrējams domēns, kas nav publisks apakšdomēns; pēc veiksmīgas pārbaudes izveido fiksētu `@cookie.CookieDomain`, citādi izrais `@cookie.CookieError::BadDomain`
- `registrable_domain(host)`: atrisina normalizēta hosta vārda (bez porta, beigu punkta, pārvērsta mazos burtos) atbilstošo eTLD+1; ja ievade ir IP, localhost, tīrs publisks apakšdomēns vai sintaktiski kļūdains, atgriež `None`
