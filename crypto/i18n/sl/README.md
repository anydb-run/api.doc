# crypto

Knjižnica kriptografskih primitivov in razširitev za naključne bajte, povsem implementirana v MoonBitu, ki podpira ciljni platformi Native in Wasm-GC ter ne zahteva vgrajenih kriptografskih povezav runtimea.

Zajema SHA-256, SHA-1, HMAC-SHA256, PBKDF2-HMAC-SHA256, MD5 in primerjavo s konstantnim časom, s čimer izpolnjuje zahteve za avtentikacijo PostgreSQL SCRAM-SHA-256 / MD5 ter kodiranje sporočilnih povzetkov; na platformi Native naključne bajte berejo iz sistemskega vira entropije prek platformnih kriptografskih vmesnikov, v okoljih gostovanja Wasm-GC, kot so Cloudflare Workers, pa je mogoče prek vtičnic vnesti naključni vir gostitelja.

## Primer uporabe

Uvoz v `moon.pkg`:

```moonbit
import {
  "anydb/api/crypto",
}
```

Izračun sporočilnega povzetka, izpeljava ključa in primerjava s konstantnim časom:

```moonbit
// Izračunaj povzetka SHA-256 in HMAC-SHA256
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// Izvedi izpeljavo ključa PBKDF2 po pravilih SCRAM-SHA-256
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// Uporabi primerjavo s konstantnim časom, da preprečiš časovne stranske kanale
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

V okoljih brez naključne naprave operacijskega sistema (npr. Cloudflare Workers) ob zagonu registriraj naključni vir gostitelja:

```moonbit
// Vnesi generator kriptografsko varnih naključnih bajtov, ki ga zagotavlja gostitelj
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## Opis vmesnikov

### Algoritmi za povzetke in avtentikacijo

- `sha256(data)` / `sha256_hex(data)`: izračunata SHA-256 povzetek v izvirnih bajtih oziroma v obliki šestnajstičnega niza
- `sha1(data)` / `sha1_hex(data)`: izračunata SHA-1 povzetek v izvirnih bajtih oziroma v obliki šestnajstičnega niza (npr. za preverjanje povzetkov skriptov in izračune ročnega stiska)
- `hmac_sha256(key, msg)`: izračuna HMAC-SHA256 kodo za avtentikacijo sporočila
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`: izračuna izpeljani ključ PBKDF2-HMAC-SHA256
- `md5(data)` / `md5_hex(data)`: izračuna MD5 povzetek za uporabo s tradicionalno avtentikacijo PostgreSQL MD5
- `constant_time_eq(a, b)`: primerjava rezin bajtov konstantne dolžine s konstantnim časom

### Kodiranje in varno naključno ustvarjanje

- `hex_encode(data)` / `hex_decode(str)`: kodiranje v male šestnajstične znake in strogo dekodiranje šestnajstičnih nizov ASCII s parity število znakov; ob neveljavi oblike sproži `CryptoError`
- `base64_encode(data)` / `base64_decode(str)`: standardno kodiranje in dekodiranje Base64; ob napaki v obliki sproži `CryptoError`
- `base64url_encode(data)` / `base64url_decode(str)`: kodiranje in dekodiranje URL-varnega Base64 brez dopolnjevanja (RFC 4648); preverja zadnje bite in ob neveljavi vhoda sproži `CryptoError`
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`: pridobitev varno naključnih bajtov, registracija vtičnice za lasten vir naključnosti oziroma preverjanje, ali je v trenutnem okolju na voljo CSPRNG

Izvorno kodo in enotne teste najdete v [crypto](https://github.com/anydb-run/api/tree/main/crypto).
