# crypto

Knihovna kryptografických primitiv a generování náhodných bajtů implementovaná čistě v MoonBitu, která podporuje cíle Native i Wasm-GC bez závislosti na vestavěných kryptografických rozhraních runtime.

Pokrývá SHA-256, SHA-1, HMAC-SHA256, PBKDF2-HMAC-SHA256, MD5 a porovnávání s konstantním časem, čímž splňuje požadavky ověřování PostgreSQL SCRAM-SHA-256 / MD5 i potřebu kódování výpisů; náhodné bajty jsou na platformě Native načítány prostřednictvím platformních kryptografických rozhraní ze systémového zdroje entropie, zatímco v prostředích Wasm-GC, jako jsou Cloudflare Workers, lze prostřednictvím háčků vložit náhodný zdroj z hostitelského prostředí.

## Příklady použití

Importujte do `moon.pkg`:

```moonbit
import {
  "anydb/api/crypto",
}
```

Výpočet výpisu zprávy, odvození klíče a porovnání s konstantním časem:

```moonbit
// Výpočet výpisů SHA-256 a HMAC-SHA256
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// Odvození klíče pomocí PBKDF2 podle pravidel SCRAM-SHA-256
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// Použití porovnání s konstantním časem k zabránění časovým kanálům
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

V prostředích bez operačního systému a zařízení pro náhodná data (např. Cloudflare Workers) zaregistrujte při spuštění náhodný zdroj z hostitelského prostředí:

```moonbit
// Vložte generátor kryptograficky bezpečných náhodných bajtů poskytovaný hostitelem
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## Popis rozhraní

### Algoritmy výpisů a ověřování

- `sha256(data)` / `sha256_hex(data)`: Vypočítá výpis SHA-256 z původních bajtů nebo z řetězce v hexadecimálním tvaru
- `sha1(data)` / `sha1_hex(data)`: Vypočítá výpis SHA-1 z původních bajtů nebo z řetězce v hexadecimálním tvaru (např. ověření výpisu skriptu a výpočet při navázání spojení)
- `hmac_sha256(key, msg)`: Vypočítá ověřovací kód zprávy HMAC-SHA256
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`: Vypočítá odvozený klíč pomocí PBKDF2-HMAC-SHA256
- `md5(data)` / `md5_hex(data)`: Vypočítá výpis MD5 pro použití v tradičním ověřování MD5 v PostgreSQL
- `constant_time_eq(a, b)`: Porovnání řezů bajtů konstantní délky s konstantním časem

### Kódování a bezpečná náhodnost

- `hex_encode(data)` / `hex_decode(str)`: Kódování do hexadecimálního tvaru s malými písmeny a striktní dekódování hexadecimálního ASCII řetězce s sudou délkou; při neplatném formátu vyvolá `CryptoError`
- `base64_encode(data)` / `base64_decode(str)`: Standardní kódování a dekódování Base64; při chybném formátu vyvolá `CryptoError`
- `base64url_encode(data)` / `base64url_decode(str)`: Kódování a dekódování URL bezpečného Base64 bez doplňování (RFC 4648); ověřuje koncové bity a při neplatném vstupu vyvolá `CryptoError`
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`: Získání bezpečných náhodných bajtů, registrace háčku pro vlastní zdroj náhodnosti a zjištění, zda aktuální prostředí disponuje dostupným CSPRNG

Zdrojový kód a jednotkové testy najdete v [crypto](https://github.com/anydb-run/api/tree/main/crypto).
