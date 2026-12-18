# hix/cookie/psl

Analisi del dominio registrabile e estensione della policy del dominio Cookie basate sull'elenco dei suffissi pubblici.

Rimuove i suffissi pubblici multilivello e valida porte e caratteri non consentiti tramite la libreria di regole integrata, fornendo a [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) una policy `CookieDomain` per la condivisione automatica dei Cookie tra sottodomini.

## Esempio di utilizzo

Importa in `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

Estrae automaticamente il dominio registrabile della richiesta e condivide i Cookie del dispositivo:

```moonbit
// Imposta automaticamente il Cookie Domain di api.example.com.cn su example.com.cn
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// Analizza e valida separatamente il dominio registrabile
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## Descrizione dell'interfaccia

- `auto_tld()`: restituisce una policy `@cookie.CookieDomain` che calcola dinamicamente il dominio registrabile eTLD+1 in base al dominio della richiesta; in caso di dominio a singola etichetta, IP o puro suffisso pubblico esegue il fallback su Host-Only
- `fixed(domain)`: valida che l'input sia un dominio registrabile valido e non un suffisso pubblico; in caso positivo costruisce un `@cookie.CookieDomain` fisso, altrimenti genera `@cookie.CookieError::BadDomain`
- `registrable_domain(host)`: risolve l'eTLD+1 corrispondente al nome host normalizzato (rimozione della porta, del punto finale e conversione in minuscolo); restituisce `None` se l'input è un IP, localhost, un puro suffisso pubblico o sintatticamente non valido
