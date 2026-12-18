# crypto

Ett kryptografiskt primitiv- och bibliotek för slumpmässiga bytes implementerat helt i MoonBit, som stöder både Native- och Wasm-GC-mål utan att kräva inbyggda kryptografiska bindningar i körtiden.

Täcker SHA-256, SHA-1, HMAC-SHA256, PBKDF2-HMAC-SHA256, MD5 samt jämförelse med konstant tid, vilket uppfyller kraven för PostgreSQL SCRAM-SHA-256/MD5-autentisering och hashkodning. För slumpmässiga bytes läser Native-versionen systemets entropikälla via plattformens kryptografiska gränssnitt, medan Wasm-GC-värdmiljöer som Cloudflare Workers kan injicera en värdgenererad slumpmässig källa via en hook.

## Användningsexempel

Importera i `moon.pkg`:

```moonbit
import {
  "anydb/api/crypto",
}
```

Beräkna meddelandehash, härled nycklar och utför jämförelse med konstant tid:

```moonbit
// Beräkna SHA-256- och HMAC-SHA256-hashar
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// Utför PBKDF2-nyckelhärledning enligt SCRAM-SHA-256-reglerna
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// Använd jämförelse med konstant tid för att undvika tidbaserade sidokanalsattacker
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

I miljöer utan slumpmässig enhet i operativsystemet (t.ex. Cloudflare Workers), registrera en värdgenererad slumpmässig källa vid start:

```moonbit
// Injicera en värdlevererad kryptografiskt säker slumpmässig bytegenerator
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## Gränssnittsbeskrivning

### Hash- och autentiseringsalgoritmer

- `sha256(data)` / `sha256_hex(data)`: Beräknar SHA-256 för råa bytes eller en hexadecimal sträng
- `sha1(data)` / `sha1_hex(data)`: Beräknar SHA-1 för råa bytes eller en hexadecimal sträng (t.ex. för skript-hashverifiering och handskakningsberäkningar)
- `hmac_sha256(key, msg)`: Beräknar HMAC-SHA256-meddelandeautentiseringskoden
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`: Beräknar en härledd nyckel med PBKDF2-HMAC-SHA256
- `md5(data)` / `md5_hex(data)`: Beräknar en MD5-hash för användning med PostgreSQLs traditionella MD5-autentisering
- `constant_time_eq(a, b)`: Utför en jämförelse med konstant tid mellan byte-slices av samma längd

### Kodning och säker slumpmässighet

- `hex_encode(data)` / `hex_decode(str)`: Kodar till och avkodar från hexadecimalt format med små bokstäver och strikt jämnt antal tecken; kastar `CryptoError` vid ogiltigt format
- `base64_encode(data)` / `base64_decode(str)`: Standardkodning och -avkodning för Base64; kastar `CryptoError` vid felaktigt format
- `base64url_encode(data)` / `base64url_decode(str)`: Kodning och avkodning för URL-säker Base64 utan fyllnad (RFC 4648); validerar efterföljande bitar och kastar `CryptoError` vid ogiltig indata
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`: Hämtar säkra slumpmässiga bytes, registrerar en anpassad hook för slumpmässig data samt kontrollerar om den aktuella miljön har tillgång till en CSPRNG

Se [crypto](https://github.com/anydb-run/api/tree/main/crypto) för källkod och enhetstester.
