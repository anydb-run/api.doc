# hix/cookie/psl

Analyse des domaines enregistrables basée sur la liste des suffixes publics et extension de la stratégie de domaine pour les cookies.

Supprime les suffixes publics à plusieurs niveaux en s'appuyant sur une bibliothèque de règles intégrée, valide les ports et les caractères illégaux, et fournit à [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) une stratégie `CookieDomain` permettant le partage automatique des cookies entre sous-domaines.

## Exemples d'utilisation

Importez dans `moon.pkg` :

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

Extraction automatique du domaine enregistrable de la requête et partage des cookies de l'appareil :

```moonbit
// Définit automatiquement le Cookie Domain de api.example.com.cn sur example.com.cn
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// Analyse et valide séparément le domaine enregistrable
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## Description des interfaces

- `auto_tld()` : renvoie une stratégie `@cookie.CookieDomain` calculée dynamiquement pour l'eTLD+1 du domaine enregistrable en fonction du domaine de la requête. En cas de domaine à une seule étiquette, d'adresse IP ou de suffixe public pur, elle revient à Host-Only
- `fixed(domain)` : vérifie si l'entrée est un domaine enregistrable valide et non un suffixe public. Si la validation réussit, elle construit un `@cookie.CookieDomain` fixe ; sinon, elle lève une exception `@cookie.CookieError::BadDomain`
- `registrable_domain(host)` : analyse l'eTLD+1 correspondant au nom d'hôte normalisé (port et point final supprimés, conversion en minuscules). Si l'entrée est une adresse IP, localhost, un suffixe public pur ou syntaxiquement invalide, elle renvoie `None`
