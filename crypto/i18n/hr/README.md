# crypto

Knjižnica kriptografskih primitiva i proširenja za nasumične bajte, potpuno implementirana u MoonBitu, koja podržava ciljeve Native i Wasm-GC bez ovisnosti o ugrađenim kriptografskim vezama runtimea.

Obuhvaća SHA-256, SHA-1, HMAC-SHA256, PBKDF2-HMAC-SHA256, MD5 i usporedbu konstantnog vremena, zadovoljavajući potrebe za PostgreSQL autentifikacijom SCRAM-SHA-256 / MD5 te kodiranjem sažetaka; na platformi Native nasumni bajtovi se čitaju iz sustavnog izvora entropije putem platformskih kriptografskih sučelja, dok se u okruženjima za Wasm-GC poput Cloudflare Workersa izvorni nasumični podaci hosta mogu ubrizgati putem kuke.

## Primjeri uporabe

Uvesti u `moon.pkg`:

```moonbit
import {
  "anydb/api/crypto",
}
```

Izračunavanje sažetka poruke, izvođenje derivacije ključa i provođenje usporedbe konstantnog vremena:

```moonbit
// Izračunavanje sažetaka SHA-256 i HMAC-SHA256
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// Izvođenje derivacije ključa PBKDF2 prema pravilima SCRAM-SHA-256
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// Upotreba usporedbe konstantnog vremena radi izbjegavanja vremenskih bočnih kanala
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

U okruženjima bez uređaja za nasumične podatke operacijskog sustava (kao što je Cloudflare Workers), registrirati izvorni nasumični podatak hosta pri pokretanju:

```moonbit
// Ubrizgavanje generatora kriptografski sigurnih nasumičnih bajtova koji pruža host
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## Opis sučelja

### Algoritmi sažetka i autentifikacije

- `sha256(data)` / `sha256_hex(data)`: izračunavanje SHA-256 sažetka u sirovim bajtovima ili kao heksadecimalni niz
- `sha1(data)` / `sha1_hex(data)`: izračunavanje SHA-1 sažetka u sirovim bajtovima ili kao heksadecimalni niz (primjerice za provjeru sažetka skripte i izračunavanje rukovanja)
- `hmac_sha256(key, msg)`: izračunavanje HMAC-SHA256 koda za autentikaciju poruke
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`: izračunavanje izvedenog ključa PBKDF2-HMAC-SHA256
- `md5(data)` / `md5_hex(data)`: izračunavanje MD5 sažetka za upotrebu u tradicionalnoj MD5 autentifikaciji PostgreSQLa
- `constant_time_eq(a, b)`: usporedba presjeka bajtova konstantnog vremena

### Kodiranje i sigurni nasumični podaci

- `hex_encode(data)` / `hex_decode(str)`: kodiranje u heksadecimalni format malim slovima i strogo dekodiranje heksadecimalnog ASCII-ja s parnom duljinom; pri nevaljanom formatu baca `CryptoError`
- `base64_encode(data)` / `base64_decode(str)`: standardno Base64 kodiranje i dekodiranje; pri pogrešnom formatu baca `CryptoError`
- `base64url_encode(data)` / `base64url_decode(str)`: Base64 bez dopune, siguran za URL (RFC 4648) kodiranje i dekodiranje; provjerava završne bitove i pri nevaljalom ulazu baca `CryptoError`
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`: dobivanje sigurnih nasumičnih bajtova, registracija kuke za prilagođeni izvor nasumičnih podataka te provjera je li u trenutačnom okruženju dostupan CSPRNG

Izvorni kod i testni slučajevi nalaze se u [crypto](https://github.com/anydb-run/api/tree/main/crypto).
