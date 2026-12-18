# crypto

Puhtalt MoonBitis rakendatud krüptograafiliste primitiivide ja juhuslike baitide laienduste raamatukogu, mis toetab nii Native kui ka Wasm-GC sihtmärke, ilma et oleks vaja tugineda käituskeskkonna sisseehitatud krüptograafia sidemetele.

Katab SHA-256, SHA-1, HMAC-SHA256, PBKDF2-HMAC-SHA256, MD5 ja konstantse ajaga võrdluse, rahuldades PostgreSQLi SCRAM-SHA-256 / MD5 autentimise ning lüüsi kodeerimise nõudeid; Native'i poolel loetakse juhuslikud baidid süsteemi entropiaallikast platvormi krüptograafia liidese kaudu, Cloudflare Workersi ja muude Wasm-GC hostikeskkondade puhul saab hosti juhuslikku allikat sisse süstida haaki abil.

## Kasutusnäide

Lisa `moon.pkg` faili:

```moonbit
import {
  "anydb/api/crypto",
}
```

Arvuta sõnumi lüüs, tuletage võti ja tehke konstantse ajaga kontroll:

```moonbit
// Arvuta SHA-256 ja HMAC-SHA256 lüüsid
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// Täida PBKDF2 võtmetuletus vastavalt SCRAM-SHA-256 reeglitele
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// Kasuta konstantse ajaga võrdlust ajasõltuvate kõrvalkanalite vältimiseks
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

Keskkondades, kus puudub operatsioonisüsteemi juhuslikuse seade (näiteks Cloudflare Workers), registreeri hosti juhuslik allikas käivitamisel:

```moonbit
// Süsta hosti pakutav krüptograafilise taseme juhuslike baitide generaator
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## Liidese kirjeldus

### Lüüsi ja autentimise algoritmid

- `sha256(data)` / `sha256_hex(data)`: arvuta SHA-256 algbaidid või kuueteistkümnendsüsteemis string
- `sha1(data)` / `sha1_hex(data)`: arvuta SHA-1 algbaidid või kuueteistkümnendsüsteemis string (näiteks skripti lüüsi kontrollimiseks ja käivituskäigu arvutamiseks)
- `hmac_sha256(key, msg)`: arvuta HMAC-SHA256 sõnumi autentimiskood
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`: arvuta PBKDF2-HMAC-SHA256 tuletatud võti
- `md5(data)` / `md5_hex(data)`: arvuta MD5 lüüs, et teenindada PostgreSQLi traditsionaalset MD5-autentimist
- `constant_time_eq(a, b)`: võrdle fikseeritud pikkusega baitide lõikeid konstantse ajaga

### Kodeerimine ja turvaline juhuslikkus

- `hex_encode(data)` / `hex_decode(str)`: kuueteistkümnendsüsteemi kodeerimine väikeste tähtedega ning rangelt paaris pikkusega ASCII kuueteistkümnendsüsteemi dekodeerimine; ebaõige vormingu korral visatakse `CryptoError`
- `base64_encode(data)` / `base64_decode(str)`: standardne Base64 kodeerimine ja dekodeerimine; ebaõige vormingu korral visatakse `CryptoError`
- `base64url_encode(data)` / `base64url_decode(str)`: täiendusteta URL-turvaline Base64 (RFC 4648) kodeerimine ja dekodeerimine; kontrollitakse lõpubitte ning ebaõige sisendi korral visatakse `CryptoError`
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`: hankige turvalisi juhuslikke baite, registreerige kohandatud juhusallika haak ning kontrollige, kas käesolevas keskkonnas on saadaval CSPRNG

Lähtekood ja ühiktestid asuvad aadressil [crypto](https://github.com/anydb-run/api/tree/main/crypto).
