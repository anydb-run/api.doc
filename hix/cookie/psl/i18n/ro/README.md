# hix/cookie/psl

Extensii pentru analizarea numelor de domeniu înregistrabile și politica de domeniu pentru cookie-uri, bazate pe lista de sufixe publice.

Eliminarea sufixelor publice cu mai multe niveluri pe baza unei biblioteci integrate de reguli și validarea porturilor și a caracterelor nepermise, oferind pentru [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) o politică `CookieDomain` de partajare automată a cookie-urilor între subdomenii.

## Exemplu de utilizare

Introduceți în `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

Extrage automat numele de domeniu înregistrabil din cerere și partajează cookie-urile dispozitivului:

```moonbit
// Setează automat Cookie Domain pentru api.example.com.cn la example.com.cn
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// Analizează și validează separat numele de domeniu înregistrabil
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## Descrierea interfețelor

- `auto_tld()`: returnează o politică `@cookie.CookieDomain` care calculează dinamic eTLD+1 pentru numele de domeniu înregistrabil pe baza numelui de domeniu din cerere; în cazul unui nume de domeniu cu o singură etichetă, al unei adrese IP sau al unui sufix public pur, revine la Host-Only
- `fixed(domain)`: validează dacă intrarea este un nume de domeniu înregistrabil valid și care nu este un sufix public; dacă validarea reușește, construiește un `@cookie.CookieDomain` fix, altfel aruncă `@cookie.CookieError::BadDomain`
- `registrable_domain(host)`: analizează eTLD+1 corespunzător numelui de gazdă standardizat (eliminând portul, punctul final și convertind în litere mici); dacă intrarea este o adresă IP, localhost, un sufix public pur sau are o sintaxă invalidă, returnează `None`
