# crypto

Et kryptografisk primitiv- og tilfældig-byteudvidelsesbibliotek implementeret udelukkende i MoonBit, som understøtter både Native- og Wasm-GC-mål uden afhængighed af runtime-indbyggede kryptografibindings.

Dækker SHA-256, SHA-1, HMAC-SHA256, PBKDF2-HMAC-SHA256, MD5 samt tidskonstant sammenligning og opfylder kravene til PostgreSQLs SCRAM-SHA-256/MD5-godkendelse samt hashkodning; tilfældige bytes læses på Native-platformen via platformens kryptografiske grænseflade fra systemets entropikilde, mens der i Wasm-GC-værtmiljøer som Cloudflare Workers kan injiceres en værtstilfældighedskilde via hooks.

## Brugseksempel

Importér i `moon.pkg`:

```moonbit
import {
  "anydb/api/crypto",
}
```

Beregn meddelelseshash, udled nøgler og udfør tidskonstant validering:

```moonbit
// Beregn SHA-256- og HMAC-SHA256-hash
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// Udfør PBKDF2-nøgleudledning ifølge SCRAM-SHA-256-reglerne
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// Brug tidskonstant sammenligning for at undgå tidsbaserede sidekanaler
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

I miljøer uden operativsystemets tilfældighedsenhed (f.eks. Cloudflare Workers) registreres værtens tilfældighedskilde ved opstart:

```moonbit
// Injicer en kryptografisk tilfældig-bytegenerator leveret af værten
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## Grænsefladebeskrivelse

### Hash- og godkendelsesalgoritmer

- `sha256(data)` / `sha256_hex(data)`: Beregner SHA-256 som rå bytes eller som en hexadecimal streng
- `sha1(data)` / `sha1_hex(data)`: Beregner SHA-1 som rå bytes eller som en hexadecimal streng (f.eks. til hashvalidering af scripts og håndtryksberegning)
- `hmac_sha256(key, msg)`: Beregner HMAC-SHA256-meddelelsesautentifikationskoden
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`: Beregner den udledte nøgle med PBKDF2-HMAC-SHA256
- `md5(data)` / `md5_hex(data)`: Beregner en MD5-hash til brug med PostgreSQLs traditionelle MD5-godkendelse
- `constant_time_eq(a, b)`: Tidskonstant sammenligning af bytesektioner med fast længde

### Kodning og sikker tilfældighed

- `hex_encode(data)` / `hex_decode(str)`: Hexadecimal kodning med små bogstaver samt streng afkodning af ASCII-hex med lige antal tegn; kaster `CryptoError` ved ugyldigt format
- `base64_encode(data)` / `base64_decode(str)`: Standard Base64-kodning og -afkodning; kaster `CryptoError` ved formatfejl
- `base64url_encode(data)` / `base64url_decode(str)`: URL-sikker Base64-kodning og -afkodning uden opfyldning (RFC 4648); validerer de sidste bits og kaster `CryptoError` ved ugyldig input
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`: Henter sikre tilfældige bytes, registrerer en brugerdefineret tilfældighedskilde-hook og undersøger, om det aktuelle miljø har en tilgængelig CSPRNG

Se kildekoden og enhedstestene i [crypto](https://github.com/anydb-run/api/tree/main/crypto).
