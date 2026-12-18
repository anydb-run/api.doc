# crypto

Bibliotekë për primitiva kriptografike dhe zgjerim të byte-ave të rastësishëm, e implementuar plotësisht me MoonBit, që mbështet njëkohësisht objektivat Native dhe Wasm-GC, pa pasur nevojë për lidhje kriptografike të integruara në kohën e ekzekutimit.

Mbulon SHA-256, SHA-1, HMAC-SHA256, PBKDF2-HMAC-SHA256, MD5 dhe krahasimin me kohë konstante, duke përmbushur kërkesat e autentikimit PostgreSQL SCRAM-SHA-256 / MD5 si dhe të kodimit të përmbledhjeve; byte-t e rastësishëm në anën Native lexojnë burimin e entropisë së sistemit përmes ndërfaqes kriptografike të platformës, ndërsa në mjedise pritëse Wasm-GC si Cloudflare Workers mund të injektohet përmes kthjellësve një burim rastësie i pritësit.

## Shembull përdorimi

Importoni në `moon.pkg`:

```moonbit
import {
  "anydb/api/crypto",
}
```

Llogaritni përmbledhjen e mesazhit, nxirrni çelësin dhe kryeni verifikim me kohë konstante:

```moonbit
// Llogarit përmbledhjet SHA-256 dhe HMAC-SHA256
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// Ekzekuto nxjerrjen e çelësit PBKDF2 sipas rregullave SCRAM-SHA-256
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// Përdor krahasim me kohë konstante për të shmangur kanalin anësor kohor
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

Në mjedise pa pajisje rastësie të sistemit operativ (si Cloudflare Workers), regjistro burimin e rastësisë së pritësit gjatë nisjes:

```moonbit
// Injeko gjeneratorin e byte-ave të rastësishëm të nivelit kriptografik të ofruar nga pritësi
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## Dokumentim i ndërfaqes

### Algoritmet e përmbledhjes dhe të autentikimit

- `sha256(data)` / `sha256_hex(data)`: Llogarit SHA-256 si byte të papërpunuar ose si varg hexadecimal
- `sha1(data)` / `sha1_hex(data)`: Llogarit SHA-1 si byte të papërpunuar ose si varg hexadecimal (p.sh. verifikimi i përmbledhjes së skriptit dhe llogaritja e dorëzimit)
- `hmac_sha256(key, msg)`: Llogarit kodin e autentikimit të mesazhit HMAC-SHA256
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`: Llogarit çelësin e nxjerrë me PBKDF2-HMAC-SHA256
- `md5(data)` / `md5_hex(data)`: Llogarit përmbledhjen MD5 për përdorim me autentikimin tradicional MD5 të PostgreSQL
- `constant_time_eq(a, b)`: Krahasim me kohë konstante i feteve byte-ash me gjatësi të barabartë

### Kodimi dhe rastësia e sigurt

- `hex_encode(data)` / `hex_decode(str)`: Kodim në hexadecimal me shkronja të vogla dhe dekodim me rigorozitet i vargjeve hexadecimale ASCII me gjatësi çift; kur formati është i pavlefshëm, hedh `CryptoError`
- `base64_encode(data)` / `base64_decode(str)`: Kodim dhe dekodim sipas standardit Base64; kur formati është i pavlefshëm, hedh `CryptoError`
- `base64url_encode(data)` / `base64url_decode(str)`: Kodim dhe dekodim Base64 i sigurt për URL pa mbushje (RFC 4648); verifikon bitat e fundit dhe hedh `CryptoError` kur hyrja është e pavlefshme
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`: Merr byte-t e rastësishëm të sigurt, regjistron kthjellës për burim rastësie të personalizuar dhe kontrollon nëse mjedisi aktual disponon CSPRNG

Kodi burim dhe testet e njësisë shihen te [crypto](https://github.com/anydb-run/api/tree/main/crypto).
