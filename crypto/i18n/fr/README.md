# crypto

Bibliothèque d'extensions pour primitives cryptographiques et octets aléatoires entièrement implémentée en MoonBit, prenant en charge les cibles Native et Wasm-GC sans dépendre des liaisons cryptographiques intégrées au runtime.

Couvre SHA-256, SHA-1, HMAC-SHA256, PBKDF2-HMAC-SHA256, MD5 et la comparaison à temps constant, répondant aux besoins d'authentification PostgreSQL SCRAM-SHA-256 / MD5 ainsi que d'encodage de résumés ; côté Native, les octets aléatoires lisent la source d'entropie du système via les interfaces cryptographiques de la plateforme, tandis que dans les environnements hôtes Wasm-GC comme Cloudflare Workers, une source d'aléa hôte peut être injectée via un hook.

## Exemples d'utilisation

Importer dans `moon.pkg` :

```moonbit
import {
  "anydb/api/crypto",
}
```

Calculer un résumé de message, dériver une clé et effectuer une vérification à temps constant :

```moonbit
// Calculer les résumés SHA-256 et HMAC-SHA256
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// Exécuter la dérivation de clé PBKDF2 selon les règles SCRAM-SHA-256
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// Utiliser la comparaison à temps constant pour éviter les canaux temporels
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

Dans les environnements sans dispositif aléatoire du système d'exploitation (comme Cloudflare Workers), enregistrer la source d'aléa hôte au démarrage :

```moonbit
// Injecter le générateur d'octets aléatoires de niveau cryptographique fourni par l'hôte
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## Description des interfaces

### Algorithmes de résumé et d'authentification

- `sha256(data)` / `sha256_hex(data)` : calculer le résumé SHA-256 en octets bruts ou en chaîne hexadécimale
- `sha1(data)` / `sha1_hex(data)` : calculer le résumé SHA-1 en octets bruts ou en chaîne hexadécimale (par exemple pour la vérification de résumés de scripts et les calculs de handshake)
- `hmac_sha256(key, msg)` : calculer le code d'authentification de message HMAC-SHA256
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)` : calculer la clé dérivée PBKDF2-HMAC-SHA256
- `md5(data)` / `md5_hex(data)` : calculer le résumé MD5, destiné à l'authentification MD5 traditionnelle de PostgreSQL
- `constant_time_eq(a, b)` : comparer à temps constant des tranches d'octets de longueur fixe

### Encodage et aléa sécurisé

- `hex_encode(data)` / `hex_decode(str)` : encodage hexadécimal en minuscules et décodage hexadécimal ASCII strict de longueur paire ; lève `CryptoError` en cas de format invalide
- `base64_encode(data)` / `base64_decode(str)` : encodage et décodage Base64 standard ; lève `CryptoError` en cas d'erreur de format
- `base64url_encode(data)` / `base64url_decode(str)` : encodage et décodage Base64 URL-safe sans remplissage (RFC 4648) ; vérifie les bits de fin et lève `CryptoError` en cas d'entrée invalide
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()` : obtenir des octets aléatoires sécurisés, enregistrer un hook de source d'aléa personnalisée et vérifier si l'environnement actuel dispose d'un CSPRNG disponible

Le code source et les tests unitaires sont disponibles dans [crypto](https://github.com/anydb-run/api/tree/main/crypto).
