# crypto

Puhtaasti MoonBitilla toteutettu salausrakennusaineiden ja satunnaisten bittien laajennuskirjasto, joka tukee sekä Native- että Wasm-GC-kohteita ilman ajonaikaiseen ympäristöön sisäänrakennettuja kryptografisia sidoksia.

Tukee SHA-256, SHA-1, HMAC-SHA256, PBKDF2-HMAC-SHA256, MD5 sekä vakioaika-vertailua, jolloin PostgreSQLin SCRAM-SHA-256 / MD5 -tunnistautumisen ja tiisteyttämisen vaatimukset täyttyvät. Satunnaiset bittit luetaan Native-puolella järjestelmän entropialähteestä alustan kryptografiarajapinnan kautta, ja Cloudflare Workersin kaltaisissa Wasm-GC-isäntäympäristöissä isännän satunnaislähteeseen voidaan tehdä koukku.

## Käyttöesimerkki

Tuonti tiedostoon `moon.pkg`:

```moonbit
import {
  "anydb/api/crypto",
}
```

Viestin tiivisteen laskeminen, avaimen johtaminen ja vakioaika-vertailu:

```moonbit
// Lasketaan SHA-256- ja HMAC-SHA256-tiivisteen
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// Suoritetaan PBKDF2-avaimenjohtaminen SCRAM-SHA-256-sääntöjen mukaisesti
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// Vältetään aikaperusteiset sivukanavat käyttämällä vakioaika-vertailua
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

Ympäristöissä, joissa ei ole käyttöjärjestelmän satunnaislaitetta (kuten Cloudflare Workers), isännän satunnaislähde rekisteröidään käynnistyksen yhteydessä:

```moonbit
// Rekisteröidään isännän tarjoama kryptografisen tason satunnaisten bittien generaattori
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## Rajapinnan kuvaus

### Tiivistelmä- ja tunnistautumisalgoritmit

- `sha256(data)` / `sha256_hex(data)`: laskee SHA-256-tiivisteen alkuperäisinä bittiverkkoina tai heksadesimaalimerkkijonona
- `sha1(data)` / `sha1_hex(data)`: laskee SHA-1-tiivisteen alkuperäisinä bittiverkkoina tai heksadesimaalimerkkijonona (esim. skriptien tiistarkistukseen ja käsittelyprotokollan laskentaan)
- `hmac_sha256(key, msg)`: laskee HMAC-SHA256-viestintunnisteen
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`: laskee PBKDF2-HMAC-SHA256-avaimen
- `md5(data)` / `md5_hex(data)`: laskee MD5-tiivisteen PostgreSQL:n perinteistä MD5-tunnistautumista varten
- `constant_time_eq(a, b)`: vertaa vakiolevyisiä bittipalkkeja vakioajassa

### Koodaus ja turvallinen satunnaisuus

- `hex_encode(data)` / `hex_decode(str)`: pienillä kirjaimilla toteutettu heksadesimaalikoodaus sekä tarkka, parillisen pituisen ASCII-heksadesimaalin dekoodaus; virheellinen muoto aiheuttaa virheen `CryptoError`
- `base64_encode(data)` / `base64_decode(str)`: standardin mukainen Base64-koodaus ja -dekoodaus; virheellinen muoto aiheuttaa virheen `CryptoError`
- `base64url_encode(data)` / `base64url_decode(str)`: täydentämätön, URL-turvallinen Base64 (RFC 4648) -koodaus ja -dekoodaus; tarkistaa loppubitit ja aiheuttaa virheen `CryptoError` virheellisellä syötteellä
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`: hakee turvallisia satunnaisia byteja, rekisteröi mukautetun satunnaislähteen koukun sekä tarkistaa, onko nykyisessä ympäristössä käytettävissä CSPRNG

Lähdekoodi ja yksikkötestit löytyvät osoitteesta [crypto](https://github.com/anydb-run/api/tree/main/crypto).
