# demo/app

Paquet central d'assemblage des routes pour une application full-stack multi-cibles, compatible avec les environnements Native et Cloudflare Workers.

Intègre les services RPC `/todo` et `/probe` générés par le générateur de code, le point de terminaison de vérification de l'état `/health`, le captcha par clic, les cookies d'appareil, la limitation du débit des corps de requête, le CORS, l'analyse de l'IP réelle ainsi que les middlewares de journalisation de la chaîne d'appels.

Consultez [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) et [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) pour la définition des interfaces d'exemple, et [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen) pour le code généré.

## Exemples d'utilisation

Importez dans `moon.pkg` :

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

Construisez le service de routage et montez-le sur le serveur HTTP hôte :

```moonbit
// Construisez une instance du service en utilisant le stockage par défaut du captcha en mémoire
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// ou transmettez explicitement un stockage personnalisé pour le captcha (par exemple @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

Lancez les tests d'intégration complets pour vérifier la vérification de l'état, le captcha, les appels RPC en masse, les envois en flux et les interfaces de détection :

```bash
moon test demo/app
```

## Description des interfaces

- `DEFAULT_BODY_LIMIT` : limite par défaut de la taille du corps de requête en octets, fixée à 1 MiB
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)` : construit un `@srv.Service` complet en utilisant le stockage du captcha en mémoire ; si aucune valeur de sel de longueur valide n'est fournie, une valeur aléatoire est automatiquement générée
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)` : construit le service de routage en utilisant n'importe quel backend de stockage implémentant `@captcha.Store`, puis y monte successivement la vérification de l'état, les routes RPC générées, ainsi que `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp` et `TraceLog`
- `reset_demo_state()` : réinitialise l'état du stockage des tâches à faire en mémoire utilisé dans l'exemple (pour l'isolation des tests)
