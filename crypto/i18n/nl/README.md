# crypto

Een in pure MoonBit geïmplementeerde uitbreidingsbibliotheek voor cryptografische primitieven en willekeurige bytes, die zowel Native- als Wasm-GC-doelen ondersteunt zonder afhankelijkheid van ingebouwde cryptografische bindings in de runtime.

Ondersteunt SHA-256, SHA-1, HMAC-SHA256, PBKDF2-HMAC-SHA256, MD5 en tijdsconstante vergelijking, en dekt de vereisten voor PostgreSQL SCRAM-SHA-256 / MD5-authenticatie en hash-codering; willekeurige bytes worden op Native via platformcryptografische interfaces gelezen uit de systeem-entropiebron, en in Wasm-GC-hostomgevingen zoals Cloudflare Workers kan via een hook een willekeurige bron vanuit de host worden geïnjecteerd.

## Gebruiksvoorbeelden

Importeer in `moon.pkg`:

```moonbit
import {
  "anydb/api/crypto",
}
```

Een bericht-hash berekenen, een sleutel afleiden en een tijdsconstante verificatie uitvoeren:

```moonbit
// SHA-256- en HMAC-SHA256-hashes berekenen
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// PBKDF2-sleutelafleiding uitvoeren volgens de SCRAM-SHA-256-regels
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// Tijdsconstante vergelijking gebruiken om timing-sidechannels te voorkomen
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

In omgevingen zonder willekeurige device van het besturingssysteem (zoals Cloudflare Workers) de willekeurige bron van de host registreren bij het opstarten:

```moonbit
// Een door de host geleverde cryptografische willekeurige-bytegenerator injecteren
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## Interfacebeschrijving

### Hash- en authenticatiealgoritmen

- `sha256(data)` / `sha256_hex(data)`: berekent de SHA-256-hash als ruwe bytes of als hexadecimale string
- `sha1(data)` / `sha1_hex(data)`: berekent de SHA-1-hash als ruwe bytes of als hexadecimale string (bijv. voor script-hashverificatie en handshake-berekeningen)
- `hmac_sha256(key, msg)`: berekent de HMAC-SHA256-berichtauthenticatiecode
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`: berekent de afgeleide sleutel met PBKDF2-HMAC-SHA256
- `md5(data)` / `md5_hex(data)`: berekent de MD5-hash voor traditionele PostgreSQL MD5-authenticatie
- `constant_time_eq(a, b)`: tijdsconstante vergelijking van byte slices van vaste lengte

### Codering en veilige willekeurigheid

- `hex_encode(data)` / `hex_decode(str)`: hexadecimale codering (kleine letters) en strikte decodering van ASCII hexadecimale strings met even lengte; bij ongeldig formaat wordt `CryptoError` gegenereerd
- `base64_encode(data)` / `base64_decode(str)`: standaard Base64-codering en -decodering; bij ongeldig formaat wordt `CryptoError` gegenereerd
- `base64url_encode(data)` / `base64url_decode(str)`: paddingvrije, URL-veilige Base64 (RFC 4648) voor codering en decodering; controleert de laatste bits en genereert `CryptoError` bij ongeldige invoer
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`: levert veilige willekeurige bytes op, registreert een aangepaste hook voor een willekeurige bron en controleert of de huidige omgeving een beschikbare CSPRNG heeft

Zie de broncode en unittests in [crypto](https://github.com/anydb-run/api/tree/main/crypto).
