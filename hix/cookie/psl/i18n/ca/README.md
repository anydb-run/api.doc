# hix/cookie/psl

Resolució de dominis registrables basada en la llista de sufixos públics i ampliació de la política de domini de galetes.

Basat en una biblioteca de regles integrada, elimina els sufixos públics multinivell i comprova els ports i els caràcters no vàlids; proporciona la política `CookieDomain` per compartir automàticament les galetes entre subdominis per a [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie).

## Exemple d'ús

Importa-ho a `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

Extracció automàtica del domini registrable de la sol·licitud i compartició de les galetes de l'aparell:

```moonbit
// Estableix automàticament el domini de la galeta d'api.example.com.cn com a example.com.cn
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// Resol i comprova per separat el domini registrable
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## Descripció de les interfícies

- `auto_tld()`: retorna una política `@cookie.CookieDomain` que calcula dinàmicament l'eTLD+1 del domini registrable a partir del domini de la sol·licitud; davant d'un domini d'una sola etiqueta, una adreça IP o un sufix públic pur, torna a Host-Only
- `fixed(domain)`: comprova si l'entrada és un domini registrable vàlid i no pas un sufix públic; si és vàlid, construeix un `@cookie.CookieDomain` fix, i en cas contrari llança `@cookie.CookieError::BadDomain`
- `registrable_domain(host)`: resol l'eTLD+1 corresponent al nom d'amfitrió normalitzat (sense port, sense el punt final i en minúscules); si l'entrada és una adreça IP, localhost, un sufix públic pur o és sintàcticament invàlid, retorna `None`
