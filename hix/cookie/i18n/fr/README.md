# hix/cookie

Middleware d'émission, de renouvellement automatique et d'extraction asynchrone de l'identité utilisateur pour cookies d'appareil sans état (nom par défaut `i`).

Chaque identifiant d'appareil est encodé sous forme de chaîne base64url de 26 caractères, combinant un nombre aléatoire cryptographique de 16 octets et un codage sur 3 octets des jours depuis l'émission. Lors de la première visite, un cookie persistant `HttpOnly` est automatiquement émis ; à l'atteinte de l'intervalle de renouvellement, il est renouvelé par rotation. L'ID de session utilisateur peut être chargé paresseusement à la demande.

Pour extraire automatiquement le domaine enregistrable eTLD+1 à partir de la liste des suffixes publics afin de partager des cookies entre sous-domaines, associez ce middleware à [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl).

## Exemple d'utilisation

Importez dans `moon.pkg` :

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Configurez le middleware et extrayez l'identifiant de l'appareil et de l'utilisateur dans la fonction de traitement RPC :

```moonbit
// Construit un middleware avec un rappel de recherche d'identité utilisateur
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // Renvoie 0UL pour un visiteur, un ID utilisateur non nul pour un utilisateur connecté
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// Extraction à la demande dans la fonction de traitement RPC (résultat automatiquement mis en cache au sein du même lot)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## Spécifications de l'interface

### Middleware et stratégies de nom de domaine

- `CookieI()` : construit le middleware par défaut pour cookies d'appareil (nom `"i"`, domaine actuel uniquement, renouvellement par défaut tous les 12 jours)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)` : construit et attache un rappel d'analyse asynchrone de l'identité utilisateur ; ce dernier accepte en plus un objet `@srv.Request`
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)` : configure le nom du cookie, la stratégie de domaine, l'attribut `Secure` et la confiance accordée à `X-Forwarded-Host`
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)` : définit l'intervalle de renouvellement et la source d'horodatage
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)` : définit ou remplace l'analyseur asynchrone d'identité utilisateur pour une instance existante
- `CookieI::wrap(next)` : implémente `@srv.Layer` en injectant l'identifiant d'appareil et le rappel de recherche dans les propriétés de la requête, puis en écrivant `Set-Cookie` si nécessaire
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)` : définit une stratégie `Domain` de type Host-Only, fixe ou à résolution personnalisée

### Extraction de l'identité et types de données

- `extract_device(ctx)` : extrait le `DeviceId` du lot courant ; si aucun middleware n'est attaché, un nouvel identifiant est généré temporairement
- `extract_guest_uid(ctx)` : appelle le rappel de recherche configuré pour extraire le `GuestUid` (valeur `0` si non connecté) et partage le cache du lot avec `extract_uid`
- `extract_uid(ctx)` : extrait le `Uid` de l'utilisateur connecté ; si la recherche renvoie `0`, une erreur d'état `NeedSignin` est levée
- `DeviceId` : fournit `to_bytes()`, `to_base64()` (clé de routage de 22 caractères), `is_new()` et `is_renewed()`
- `Uid` / `GuestUid` : types d'enveloppe pour l'identité utilisateur ; obtention de l'identifiant `UInt64` via `val()`
- `CookieError` : erreurs de validation de configuration, incluant `BadDomain`, `BadName` et `message()`

### Encodage et fonctions d'aide pour les constantes

- `b64url_encode(data)` / `b64url_decode(str)` : encodage et décodage base64url sans remplissage
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)` : fonctions d'aide pour la normalisation des noms de domaine et la validation syntaxique
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC` : constantes pour le nom par défaut du cookie, la durée de renouvellement par défaut en secondes, la taille en octets de l'identifiant d'appareil et la durée de validité maximale
