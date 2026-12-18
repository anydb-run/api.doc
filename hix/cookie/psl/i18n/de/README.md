# hix/cookie/psl

Auflösung registrierbarer Domains auf Basis der Public-Suffix-Liste und Erweiterung der Cookie-Domain-Richtlinie.

Entfernt mehrstufige Public Suffixes anhand einer integrierten Regelsammlung, prüft Ports und ungültige Zeichen und stellt für [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) die `CookieDomain`-Richtlinie bereit, die Cookies automatisch über Subdomains hinweg teilt.

## Anwendungsbeispiel

In `moon.pkg` einbinden:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

Extrahiert automatisch die registrierbare Domain der Anfrage und teilt das Geräte-Cookie:

```moonbit
// Setzt die Cookie-Domain von api.example.com.cn automatisch auf example.com.cn
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// Analysiert und prüft die registrierbare Domain separat
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## Schnittstellenbeschreibung

- `auto_tld()`: Gibt eine `@cookie.CookieDomain`-Richtlinie zurück, die die eTLD+1 der registrierbaren Domain dynamisch anhand der Anfragedomain berechnet; bei Domains mit nur einem Label, IPs oder reinen Public Suffixes wird stattdessen Host-Only verwendet
- `fixed(domain)`: Prüft, ob die Eingabe eine valide, nicht öffentliche und registrierbare Domain ist; falls ja, wird eine feste `@cookie.CookieDomain` erstellt, andernfalls wird `@cookie.CookieError::BadDomain` ausgelöst
- `registrable_domain(host)`: Ermittelt die eTLD+1 für den normalisierten Hostnamen (Port und abschließender Punkt entfernt, in Kleinbuchstaben umgewandelt); ist die Eingabe eine IP, localhost, ein reiner Public Suffix oder syntaktisch ungültig, wird `None` zurückgegeben
