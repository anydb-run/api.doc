# crypto

’n Versleutelingsprimitief- en uitbreidingsbiblioteek vir ewekansige grepe, volledig in MoonBit geïmplementeer, wat sowel Native- as Wasm-GC-teikens ondersteun sonder om op ingeboude kriptografiese bindings in die tydraamwerk staat te maak.

Dek SHA-256, SHA-1, HMAC-SHA256, PBKDF2-HMAC-SHA256, MD5 en konstantetydvergeliking, en voldoen sodoende aan PostgreSQL se SCRAM-SHA-256-/MD5-autentiseringsvereistes asook behoeftes vir opsommingkodeerding; op Native-platforms word ewekansige grepe via die platform se kriptografiese koppelvlak uit die stelsel-entropiebron gelees, terwyl Wasm-GC-hostomgewings soos Cloudflare Workers die gasheer se ewekansige bron via haakfunksies kan inspuit.

## Gebruiksvoorbeelde

Voer dit in `moon.pkg` in:

```moonbit
import {
  "anydb/api/crypto",
}
```

Bereken die boodskapopsomming, lei die sleutel af en voer ’n konstantetydverifikasie uit:

```moonbit
// Bereken SHA-256- en HMAC-SHA256-opsommings
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// Voer PBKDF2-sleutelafleiding uit volgens SCRAM-SHA-256-reëls
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// Gebruik konstantetydvergeliking om tydsgebaseerde sykanaalanvalle te voorkom
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

Registreer die gasheer se ewekansige bron tydens opstart in omgewings sonder ’n bedryfstelsel-ewekansietoestel (soos Cloudflare Workers):

```moonbit
// Spuit die gasheer se kriptografiese ewekansige-greepgenerator in
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## Koppelvlakbeskrywing

### Opsomming- en autentiseringsalgoritmes

- `sha256(data)` / `sha256_hex(data)`：Bereken die SHA-256-opsomming as oorspronklike grepe of as ’n heksadesimale tekenreeks
- `sha1(data)` / `sha1_hex(data)`：Bereken die SHA-1-opsomming as oorspronklike grepe of as ’n heksadesimale tekenreeks (byvoorbeeld vir skriptopsommingverifikasie en handskakelingsberekeninge)
- `hmac_sha256(key, msg)`：Bereken die HMAC-SHA256-boodskapautentiseringskode
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`：Bereken die PBKDF2-HMAC-SHA256-afgeleide sleutel
- `md5(data)` / `md5_hex(data)`：Bereken die MD5-opsomming vir PostgreSQL se tradisionele MD5-autentisering
- `constant_time_eq(a, b)`：Vergelyk byte-snyers van vaste lengte in konstante tyd

### Kodeerding en veilige ewekansigheid

- `hex_encode(data)` / `hex_decode(str)`：Kodeer na kleinletter-heksadesimaal en ontsluit streng ewe-lengte-ASCII-heksadesimale tekenreekse; gooi `CryptoError` indien die formaat ongeldig is
- `base64_encode(data)` / `base64_decode(str)`：Standaard Base64-kodering en -ontsleuteling; gooi `CryptoError` by formaatfoute
- `base64url_encode(data)` / `base64url_decode(str)`：Kodering en ontsleuteling van opvulingsvrye, URL-veilige Base64 (RFC 4648); verifieer die laaste bits en gooi `CryptoError` by ongeldige invoer
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`：Verkry veilige ewekansige grepe, registreer ’n pasgemaakte ewekansige-bronhaak en bepaal of die huidige omgewing oor ’n beskikbare CSPRNG beskik

Sien [crypto](https://github.com/anydb-run/api/tree/main/crypto) vir die bronkode en eenheidstoetse.
