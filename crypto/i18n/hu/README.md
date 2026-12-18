# crypto

Tiszta MoonBitben megvalósított titkosítási primitívek és véletlenbájt-bővítő könyvtár, amely egyaránt támogatja a Native és Wasm-GC célokat, futtatóidős beépített kriptográfiai kötések nélkül.

Lefedi a SHA-256, SHA-1, HMAC-SHA256, PBKDF2-HMAC-SHA256, MD5 és konstans idejű összehasonlítás funkciókat, kielégítve a PostgreSQL SCRAM-SHA-256 / MD5 hitelesítési és összegzéskódolási igényeket; a véletlen bájtok Native oldalon a platform kriptográfiai interfészén keresztül olvassák a rendszer entrópiaforrását, a Cloudflare Workershez hasonló Wasm-GC gazdagépi környezetben pedig horogon keresztül injektálható a gazdagép véletlenforrása.

## Használati példa

Importálás a `moon.pkg` fájlba:

```moonbit
import {
  "anydb/api/crypto",
}
```

Üzenetösszegzés kiszámítása, kulcskiterjesztés és konstans idejű ellenőrzés:

```moonbit
// SHA-256 és HMAC-SHA256 összegzés kiszámítása
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// PBKDF2 kulcskiterjesztés végrehajtása a SCRAM-SHA-256 szabályai szerint
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// Konstans idejű összehasonlítás használata az időzítésalapú mellékcsatornák elkerülésére
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

Olyan környezetekben, ahol nincs operációs rendszerbeli véletlengeneráló eszköz (például Cloudflare Workers), indításkor regisztrálni kell a gazdagép véletlenforrását:

```moonbit
// A gazdagép által biztosított, kriptográfiai szintű véletlenbájtkeltő injektálása
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## Interfészismertetés

### Összegzés- és hitelesítési algoritmusok

- `sha256(data)` / `sha256_hex(data)`: SHA-256 nyers bájtok vagy hexadecimális karakterlánc kiszámítása
- `sha1(data)` / `sha1_hex(data)`: SHA-1 nyers bájtok vagy hexadecimális karakterlánc kiszámítása (például szkriptösszegzés-ellenőrzéshez és kézfogásszámításhoz)
- `hmac_sha256(key, msg)`: HMAC-SHA256 üzenethitelesítési kód kiszámítása
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`: PBKDF2-HMAC-SHA256 származtatott kulcs kiszámítása
- `md5(data)` / `md5_hex(data)`: MD5 összegzés kiszámítása a PostgreSQL hagyományos MD5-hitelesítéséhez
- `constant_time_eq(a, b)`: Rögzített hosszúságú bájtvágatok konstans idejű összehasonlítása

### Kódolás és biztonságos véletlengenerálás

- `hex_encode(data)` / `hex_decode(str)`: Kisbetűs hexadecimális kódolás és szigorúan páros hosszúságú ASCII hexadecimális dekódolás, érvénytelen formátum esetén `CryptoError` hibát dob
- `base64_encode(data)` / `base64_decode(str)`: Standard Base64 kódolás és dekódolás, formátumhiba esetén `CryptoError` hibát dob
- `base64url_encode(data)` / `base64url_decode(str)`: Kitöltés nélküli URL-biztonságos Base64 (RFC 4648) kódolás és dekódolás, ellenőrzi a záró biteket, és érvénytelen bemenet esetén `CryptoError` hibát dob
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`: Biztonságos véletlen bájtok lekérése, egyéni véletlenforrás-horog regisztrálása, valamint annak észlelése, hogy a jelenlegi környezet rendelkezik-e elérhető CSPRNG-vel

A forráskód és az egységtesztek a [crypto](https://github.com/anydb-run/api/tree/main/crypto) helyen találhatók.
