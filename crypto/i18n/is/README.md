# crypto

Dulprimitíf og útvíkkunarbók fyrir handahófsbíta, allan útfærð í MoonBit, sem styður bæði Native og Wasm-GC markmið án þess að krefjast innbyggðra dulmótunarbindinga í keyrsluumhverfi.

Nær yfir SHA-256, SHA-1, HMAC-SHA256, PBKDF2-HMAC-SHA256, MD5 og stöðugtímasamanburð, uppfyllir þarfir PostgreSQL við SCRAM-SHA-256 / MD5-vottun og skammtalýsingarkóðun; handahófsbitar lesa inn frá eðlislægri uppsprettu kerfisins með dulmótunargræjum pallsins á Native-hliðinni, en í Wasm-GC-gestumhverfum á borð við Cloudflare Workers má setja inn handahófsuppsprettu gestans með krókum.

## Dæmi um notkun

Innleiðið í `moon.pkg`:

```moonbit
import {
  "anydb/api/crypto",
}
```

Reiknið skilaboðalýsingu, leiðið út lykil og framkvæmið stöðugtímasamanburð:

```moonbit
// Reikna SHA-256- og HMAC-SHA256-skyrddirlýsingu
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// Framkvæma PBKDF2-lykilleiðslu samkvæmt reglum SCRAM-SHA-256
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// Nota stöðugtímasamanburð til að koma í veg fyrir tímafræðilegar hliðarrásir
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

Í umhverfum án handahófsbúnaðar stýrikerfis (t.d. Cloudflare Workers), skráið gestahandahófsuppsprettu við ræsingu:

```moonbit
// Setja inn dulmótunarstigs handahófsbitaframleiðanda frá gesti
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## Umskiptalýsing

### Skammtalýsingar og vottunarreiknirit

- `sha256(data)` / `sha256_hex(data)`: Reikna SHA-256 hráa bíta eða sextíundarstreng
- `sha1(data)` / `sha1_hex(data)`: Reikna SHA-1 hráa bíta eða sextíundarstreng (t.d. við skiptlýsingarskrótt og handhjöfðureikning)
- `hmac_sha256(key, msg)`: Reikna HMAC-SHA256 skilaboðavottunarkóða
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`: Reikna PBKDF2-HMAC-SHA256 leiðinn lykil
- `md5(data)` / `md5_hex(data)`: Reikna MD5-skyrddirlýsingu, notuð við hefðbundna MD5-vottun PostgreSQL
- `constant_time_eq(a, b)`: Stöðugtímasamanburður á bítasneiðum af föstu lengd

### Kóðun og öruggt handahóf

- `hex_encode(data)` / `hex_decode(str)`: Lágstöfu sextíundarkóðun og strang afkóðun af sextíundar-ASCII með slémanum lengd; ógild form kasta `CryptoError`
- `base64_encode(data)` / `base64_decode(str)`: Staðlað Base64 kóðun og afkóðun; villur í formi kasta `CryptoError`
- `base64url_encode(data)` / `base64url_decode(str)`: Fyllingarlaus, URL-örygg Base64 (RFC 4648) kóðun og afkóðun; sannreynir lokabita og kastar `CryptoError` við ógilda inntöku
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`: Fáa örugga handahófsbíta, skráa sérsniðinn krók fyrir handahófsuppsprettu og athuga hvort núverandi umhverfi bjóði yfir notanlegan CSPRNG

Kóðagrunnur og einingaprófanir sjást í [crypto](https://github.com/anydb-run/api/tree/main/crypto).
