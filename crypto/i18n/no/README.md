# crypto

Et utvidelsesbibliotek for kryptografiske primitive og tilfeldige bytes, implementert i ren MoonBit, som støtter både Native- og Wasm-GC-mål uten avhengighet av innebygde kryptografiske bindinger i kjøretiden.

Dekker SHA-256, SHA-1, HMAC-SHA256, PBKDF2-HMAC-SHA256, MD5 og sammenligning på konstant tid, og oppfyller kravene til PostgreSQL SCRAM-SHA-256 / MD5-autentisering samt hashkodingsbehov; tilfeldige bytes leser systemets entropikilde via plattformens kryptografiske grensesnitt på Native-siden, mens Wasm-GC-vertsmiljøer som Cloudflare Workers kan injisere en vertsbasert tilfeldighetskilde via en hook.

## Bruksempel

Importer i `moon.pkg`:

```moonbit
import {
  "anydb/api/crypto",
}
```

Beregn meldingshash, utled nøkkel og utfør verifisering på konstant tid:

```moonbit
// Beregn SHA-256- og HMAC-SHA256-hash
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// Utfør PBKDF2-nøkkelutledning i henhold til SCRAM-SHA-256-reglene
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// Bruk sammenligning på konstant tid for å unngå tidbaserte sidekanaler
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

I miljøer uten OS-nivå tilfeldighetsenhet (som Cloudflare Workers), registrer vertens tilfeldighetskilde ved oppstart:

```moonbit
// Injiser en kryptografisk sikker tilfeldig bytes-generator fra verten
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## Grensesnittbeskrivelse

### Hash- og autentiseringsalgoritmer

- `sha256(data)` / `sha256_hex(data)`: Beregner SHA-256 som rå bytes eller som hexadecimal streng
- `sha1(data)` / `sha1_hex(data)`: Beregner SHA-1 som rå bytes eller som hexadecimal streng (f.eks. for skripthashkontroll og håndtrykkberegning)
- `hmac_sha256(key, msg)`: Beregner HMAC-SHA256 meldingsautentiseringskode
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`: Beregner PBKDF2-HMAC-SHA256-utledt nøkkel
- `md5(data)` / `md5_hex(data)`: Beregner MD5-hash for PostgreSQLs tradisjonelle MD5-autentisering
- `constant_time_eq(a, b)`: Sammenligner fastlengde byte-segmenter på konstant tid

### Koding og sikker tilfeldighet

- `hex_encode(data)` / `hex_decode(str)`: Koder til lowercase hexadecimal og avkoder ASCII hexadecimal med streng partallslengde; kaster `CryptoError` ved ugyldig format
- `base64_encode(data)` / `base64_decode(str)`: Standard Base64-koding og -dekoding; kaster `CryptoError` ved ugyldig format
- `base64url_encode(data)` / `base64url_decode(str)`: Koder og dekker URL-sikker Base64 uten padding (RFC 4648), validerer avsluttende bits og kaster `CryptoError` ved ugyldig inndata
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`: Henter sikre tilfeldige bytes, registrerer en tilpasset tilfeldighetskilde-hook og undersøkler om det aktuelle miljøet har en tilgjengelig CSPRNG

Se [crypto](https://github.com/anydb-run/api/tree/main/crypto) for kildekode og enhetstester.
