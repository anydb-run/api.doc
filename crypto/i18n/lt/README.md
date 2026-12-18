# crypto

Kriptografijos primityvų ir atsitiktinių baitų plėtros biblioteka, visiška „MoonBit" kalba, palaikanti tiek „Native", tiek „Wasm-GC" tikslus, be priklausomybės nuo vykdomosios aplinkos integruotų kriptografijos ryšių.

Apima SHA-256, SHA-1, HMAC-SHA256, PBKDF2-HMAC-SHA256, MD5 ir pastovaus laiko palyginimą, užtenka „PostgreSQL" SCRAM-SHA-256 / MD5 autentifikacijai bei maišų kodavimo poreikiams; atsitiktiniai baitai „Native" pusėje gaunami per platformos kriptografijos sąsajas, skaitant sistemos entropijos šaltinį, o „Wasm-GC" prieglobos aplinkose, tokiuose kaip „Cloudflare Workers", atsitiktinių duomenų šaltinį galima įtersti per kabliukus.

## Naudojimo pavyzdžiai

Įtraukti failą `moon.pkg`:

```moonbit
import {
  "anydb/api/crypto",
}
```

Apskaičiuoti pranešimo maišą, išvesti raktą ir atlikti pastovaus laiko patikrinimą:

```moonbit
// Apskaičiuoti SHA-256 ir HMAC-SHA256 maišus
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// Pagal SCRAM-SHA-256 taisykles atlikti PBKDF2 raktų išvedimą
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// Naudoti pastovaus laiko palyginimą, kad būtų išvengta laiko kanalo šoninio informacijos nutekėjimo
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

Aplinkose, kuriose nėra operacinės sistemos atsitiktinių duomenų įrenginio (pvz., „Cloudflare Workers"), paleidimo metu užregistruoti prieglobos atsitiktinių duomenų šaltinį:

```moonbit
// Įterpti prieglobos teikiamą kriptografinio lygio atsitiktinių baitų generatorių
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## Sąsajų aprašymas

### Maišų ir autentifikavimo algoritmai

- `sha256(data)` / `sha256_hex(data)`: apskaičiuoja SHA-256 originalius baitus arba šešioliktainę eilutę
- `sha1(data)` / `sha1_hex(data)`: apskaičiuoja SHA-1 originalius baitus arba šešioliktainę eilutę (pvz., skriptų maišo patikrinimui ir susitarimo skaičiavimui)
- `hmac_sha256(key, msg)`: apskaičiuoja HMAC-SHA256 pranešimo autentifikavimo kodą
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`: apskaičiuoja PBKDF2-HMAC-SHA256 išvestinį raktą
- `md5(data)` / `md5_hex(data)`: apskaičiuoja MD5 maišą, skirtą tradicinei „PostgreSQL" MD5 autentifikacijai
- `constant_time_eq(a, b)`: pastovaus laiko palygina fiksuoto ilgio baitų pjūvius

### Kodavimas ir saugūs atsitiktiniai duomenys

- `hex_encode(data)` / `hex_decode(str)`: mažosiomis raidėmis šešioliktinis kodavimas ir griežtai lyginio ilgio ASCII šešioliktinis dekodavimas, esant netinkamam formatui išmeta `CryptoError`
- `base64_encode(data)` / `base64_decode(str)`: standartinis Base64 kodavimas ir dekodavimas, esant netinkamam formatui išmeta `CryptoError`
- `base64url_encode(data)` / `base64url_decode(str)`: be papildymo URL saugus Base64 (RFC 4648) kodavimas ir dekodavimas, tikrina galutinius bitus ir esant netinkamai įvestinei išmeta `CryptoError`
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`: gauna saugius atsitiktinius baitus, registruoja pasirinktinio atsitiktinių duomenų šaltinio kabliuką ir tikrina, ar esamoje aplinkoje prieinamas CSPRNG

Šaltinį kodą ir modulinius testus rasite kataloge [crypto](https://github.com/anydb-run/api/tree/main/crypto).
