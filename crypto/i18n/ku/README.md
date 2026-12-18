# crypto

Pirtûkek pêkhateyên şîfrekirinê û berfirehkirina byteên tesadufî ya bi temamî bi MoonBit hatî pêkanîn; di heman demê de armancên Native û Wasm-GC piştgirî dike, bêyî hewcedariya girêdanên şîfrekirinê yên navxweyî yên dema xebatandinê.

Di navbera SHA-256, SHA-1, HMAC-SHA256, PBKDF2-HMAC-SHA256, MD5 û berawirdkirina dema sabît de; pêdiviyên piştrastkirina PostgreSQL SCRAM-SHA-256 / MD5 û kodkirina kurtaxeyan pêk tîne. Byteên tesadufî li aliyê Native bi navgîniya navgîniyên şîfrekirinê yên platformê ji çavkaniyên entropiya pergalê tên xwendin; di hawîrdorên hostkirina Wasm-GC yên wek Cloudflare Workers de bi hookan dikare çavkaniya tesadufiyê ya hostê bên xistin.

## Mînakên bikaranînê

Di `moon.pkg` de tê hilanîn:

```moonbit
import {
  "anydb/api/crypto",
}
```

Kurtaxeya peyamê hesab bike, derxistina mifteyê pêk bîne û berawirdkirina dema sabît bike:

```moonbit
// Kurtaxeyên SHA-256 û HMAC-SHA256 hesab bike
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// Li gorî rêzikên SCRAM-SHA-256 derxistina mifteyê ya PBKDF2 pêk bîne
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// Berawirdkirina dema sabît bi kar bîne ji bo pêşîlêgirtina kanalên alî yên demî
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

Di hawîrdorên bê amûra tesadufiyê ya pergalê de (wek Cloudflare Workers), di destpêkê de çavkaniya tesadufiyê ya hostê qeyd bike:

```moonbit
// Hilberînerê byteên tesadufî yên asta şîfrekirinê yê ku host peyda dike bixwe bike
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## Ravekirina navgîniyan

### Algorîtmayên kurtaxe û piştrastkirinê

- `sha256(data)` / `sha256_hex(data)`: Kurtaxeya SHA-256 ya bytean ên xav an jî rêzika heksadesîmal hesab dike
- `sha1(data)` / `sha1_hex(data)`: Kurtaxeya SHA-1 ya bytean ên xav an jî rêzika heksadesîmal hesab dike (wek piştrastkirina kurtaxeya skriptan û hesabkirina destpêkirinê)
- `hmac_sha256(key, msg)`: Koda piştrastkirina peyamê ya HMAC-SHA256 hesab dike
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`: Mifteya derxistî ya PBKDF2-HMAC-SHA256 hesab dike
- `md5(data)` / `md5_hex(data)`: Kurtaxeya MD5 hesab dike, ji bo piştrastkirina kevneşopî ya MD5 a PostgreSQL tê bikaranîn
- `constant_time_eq(a, b)`: Berawirdkirina dema sabît a tomarkirina bytean ên bi dirêjahiya sabît

### Kodkirin û tesadufiya ewle

- `hex_encode(data)` / `hex_decode(str)`: Kodkirina heksadesîmal a tîpên biçûk û vekodkirina hişk a heksadesîmalên ASCII yên bi dirêjahiya cot; heke form neqanûnî be, `CryptoError` derdixe
- `base64_encode(data)` / `base64_decode(str)`: Kodkirin û vekodkirina standard a Base64; heke form xelet be, `CryptoError` derdixe
- `base64url_encode(data)` / `base64url_decode(str)`: Kodkirin û vekodkirina Base64-ê ewle ji bo URL-yê bê padding (RFC 4648); bitên dawî kontrol dike û heke têketin neqanûnî be, `CryptoError` derdixe
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`: Byteên tesadufî yên ewle distîne, hooka çavkaniya tesadufiyê ya kesane qeyd dike û kontrol dike ka hawîrdora heyî CSPRNG-ya berdest heye an na

Koda çavkanî û ceribandinên yekane li [crypto](https://github.com/anydb-run/api/tree/main/crypto) ne.
