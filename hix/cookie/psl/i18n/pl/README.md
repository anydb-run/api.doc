# hix/cookie/psl

Rozszerzenie wyznaczania rejestracyjnej domeny i polityki domeny Cookie oparte na liście sufiksów publicznych.

Odzieranie wielopoziomowych sufiksów publicznych na podstawie wbudowanej bazy reguł oraz walidacja portów i nieprawidłowych znaków; dostarczenie polityki `CookieDomain` do automatycznego współdzielenia cookie między poddomenami w [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie).

## Przykład użycia

Importowanie w `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

Automatyczne wyodrębnienie rejestracyjnej domeny żądania i współdzielenie cookie urządzenia:

```moonbit
// Automatyczne ustawienie domeny Cookie dla api.example.com.cn jako example.com.cn
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// Wyodrębnienie i walidacja rejestracyjnej domeny osobno
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## Opis interfejsu

- `auto_tld()`: zwraca politykę `@cookie.CookieDomain` dynamicznie obliczającą rejestracyjną domenę eTLD+1 na podstawie domeny żądania; w przypadku domeny jednowyrazowej, adresu IP lub samego sufiksu publicznego – fallback do Host-Only
- `fixed(domain)`: waliduje, czy wejście jest poprawną rejestracyjną domeną, która nie jest samym sufiksem publicznym; po pomyślnej walidacji tworzy stałą `@cookie.CookieDomain`, w przeciwnym razie zgłasza `@cookie.CookieError::BadDomain`
- `registrable_domain(host)`: wyznacza eTLD+1 odpowiadający znormalizowanej nazwie hosta (z pominięciem portu i końcowej kropki, zamienionej na małe litery); zwraca `None`, jeśli wejściem jest adres IP, localhost, sam sufiks publiczny lub składnia jest nieprawidłowa
