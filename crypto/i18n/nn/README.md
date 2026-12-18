# crypto

Eit bibliotek for kryptografiske primitive og utvidingar for tilfeldige byte, implementert reint i MoonBit, som støttar både Native- og Wasm-GC-mål utan å vere avhengig av innebygde kryptografibindingar i køyretida.

Dekkar SHA-256, SHA-1, HMAC-SHA256, PBKDF2-HMAC-SHA256, MD5 og tidskonstant samanlikning, og oppfyller krava til PostgreSQL SCRAM-SHA-256/MD5-autentisering og koding av hashar; tilfeldige byte lesast på Native-sida via kryptografiske plattformgrensesnitt som hentar systemets entropikjelde, medan Wasm-GC-vertsmiljø som Cloudflare Workers kan injisere ein tilfeldig kilde frå verten gjennom ein krok.

## Brukardøme

Importer i `moon.pkg`:

```moonbit
import {
  "anydb/api/crypto",
}
```

Berekn meldingshashar, utlei nøklar og utfør tidskonstant kontroll:

```moonbit
// Berekn SHA-256- og HMAC-SHA256-hashar
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// Utfør PBKDF2-nøkkelutleiing i samsvar med SCRAM-SHA-256-reglane
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// Bruk tidskonstant samanlikning for å unngå tidsbaserte sidekanalar
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

I miljø utan tilfeldigheitsenheiter i operativsystemet, til dømes Cloudflare Workers, registrerer du ein tilfeldig kilde frå verten ved oppstart:

```moonbit
// Injisér ein kryptografisk trygg tilfeldig bytegenerator frå verten
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## Grensesnittsdokumentasjon

### Hash- og autentiseringsalgoritmar

- `sha256(data)` / `sha256_hex(data)`: Berekn SHA-256 for råbyte eller ei heksadesimal streng
- `sha1(data)` / `sha1_hex(data)`: Berekn SHA-1 for råbyte eller ei heksadesimal streng (til dømes for kontroll av skripthashar og handskaking)
- `hmac_sha256(key, msg)`: Berekn HMAC-SHA256-meldingsautentiseringskoden
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`: Berekn den utleide nøkkelen med PBKDF2-HMAC-SHA256
- `md5(data)` / `md5_hex(data)`: Berekn ein MD5-hash for tradisjonell MD5-autentisering i PostgreSQL
- `constant_time_eq(a, b)`: Tidskonstant samanlikning av byteseksjonar med fast lengd

### Koding og trygg tilfeldighet

- `hex_encode(data)` / `hex_decode(str)`: Koding til heksadesimalt format med små bokstavar og streng dekoding av ASCII-heimadesimale strengar med partal lengd; kastar `CryptoError` ved ugyldig format
- `base64_encode(data)` / `base64_decode(str)`: Standard Base64-koding og -dekoding; kastar `CryptoError` ved feil format
- `base64url_encode(data)` / `base64url_decode(str)`: Fyllingsfri, URL-trygg Base64-koding og -dekoding (RFC 4648); kontrollerer avsluttande bitar og kastar `CryptoError` ved ugyldig inndata
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`: Hent trygge tilfeldige byte, registrer ein eigen krok for tilfeldigheitskjelda og sjekk om det noverande miljøet har ein tilgjengeleg CSPRNG

Kjeldekoden og einingstestane finn du i [crypto](https://github.com/anydb-run/api/tree/main/crypto).
