# crypto

Kryptografické primitíva a rozšírená knižnica pre náhodné bajty implementované výlučne v MoonBit, ktoré podporujú ciele Native aj Wasm-GC bez potreby integrovaných kryptografických väzieb v runtime.

Pokrýva SHA-256, SHA-1, HMAC-SHA256, PBKDF2-HMAC-SHA256, MD5 a porovnanie s konštantným časom, čím spĺňa požiadavky autentifikácie PostgreSQL SCRAM-SHA-256 / MD5 a kódovania výpisov; náhodné bajty sa v prostredí Native načítavajú z entropického zdroja systému prostredníctvom platformových kryptografických rozhraní, zatiaľ čo v hostiteľských prostrediach Wasm-GC, ako sú Cloudflare Workers, možno pomocou háčikov vložiť náhodný zdroj hostiteľa.

## Príklad použitia

Importujte do `moon.pkg`:

```moonbit
import {
  "anydb/api/crypto",
}
```

Vypočítajte výpis správy, odvodený kľúč a vykonajte porovnanie s konštantným časom:

```moonbit
// Vypočítajte výpisy SHA-256 a HMAC-SHA256
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// Vykonajte odvodenie kľúča PBKDF2 podľa pravidiel SCRAM-SHA-256
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// Použite porovnanie s konštantným časom, aby ste zabránili časovým vedľajším kanálom
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

V prostredí bez zariadenia na generovanie náhodných údajov operačného systému (napríklad Cloudflare Workers) pri spustení zaregistrujte náhodný zdroj hostiteľa:

```moonbit
// Vložte generátor kryptograficky bezpečných náhodných bajtov poskytovaný hostiteľom
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## Popis rozhraní

### Algoritmy výpisov a autentifikácie

- `sha256(data)` / `sha256_hex(data)`: Vypočíta SHA-256 výpis v pôvodných bajtoch alebo ako hexadecimálny reťazec
- `sha1(data)` / `sha1_hex(data)`: Vypočíta SHA-1 výpis v pôvodných bajtoch alebo ako hexadecimálny reťazec (napríklad pri overovaní výpisov skriptov a výpočtoch dohadovania)
- `hmac_sha256(key, msg)`: Vypočíta kódu overenia správy HMAC-SHA256
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`: Vypočíta odvodený kľúč PBKDF2-HMAC-SHA256
- `md5(data)` / `md5_hex(data)`: Vypočíta výpis MD5 určený na použitie v tradičnej autentifikácii MD5 v PostgreSQL
- `constant_time_eq(a, b)`: Porovnanie pevnodĺžkových rezov bajtov s konštantným časom

### Kódovanie a bezpečná náhodnosť

- `hex_encode(data)` / `hex_decode(str)`: Kódovanie do malých hexadecimálnych znakov a dekodovanie hexadecimálnych reťazcov ASCII s prísne párnej dĺžkou; pri neplatnom formáte vyhodí `CryptoError`
- `base64_encode(data)` / `base64_decode(str)`: Kódovanie a dekódovanie podľa štandardu Base64; pri chybnom formáte vyhodí `CryptoError`
- `base64url_encode(data)` / `base64url_decode(str)`: Kódovanie a dekódovanie bezpečného URL variantu Base64 bez dopĺňania (RFC 4648); overuje koncové bity a pri neplatnom vstupe vyhodí `CryptoError`
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`: Získavanie bezpečných náhodných bajtov, registrácia háčika na vlastný zdroj náhodných údajov a zistenie, či aktuálne prostredie disponuje dostupným CSPRNG

Zdrojový kód a jednotkové testy nájdete v [crypto](https://github.com/anydb-run/api/tree/main/crypto).
