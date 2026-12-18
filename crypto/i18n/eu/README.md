# crypto

MoonBit hutsean gauzatutako primitiba kriptografikoen eta byte ausartak zabaltzeko liburutegia; Native eta Wasm-GC helburuak babesten ditu, eta ez du denboraldiaren kriptografia-bindei esker behar.

SHA-256, SHA-1, HMAC-SHA256, PBKDF2-HMAC-SHA256, MD5 eta denbora konstanteko konparazioa hartzen ditu barne; PostgreSQLko SCRAM-SHA-256 / MD5 autentifikazioaren eta laburpen-kodetzeko beharrak betetzen ditu. Byte ausartak Native aldean plataforma-kriptografiaren bidez irakurtzen ditu sistemaren entropia-iturritik; Cloudflare Workers bezalako Wasm-GC ostalari-inguruneetan, ostalariaren ausartasun-iturria soket bidez injekta daiteke.

## Erabilera-adibideak

`moon.pkg` fitxategian sartu:

```moonbit
import {
  "anydb/api/crypto",
}
```

Kalkulatu mezu-laburpena, deribatu gakoa eta egiaztatu denbora konstantean:

```moonbit
// Kalkulatu SHA-256 eta HMAC-SHA256 laburpenak
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// Exekutatu PBKDF2 gakoen deribazioa SCRAM-SHA-256 arauen arabera
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// Erabili denbora konstanteko konparazioa denbora-kanal alboko erasoak saihesteko
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

Sistema eragilearen ausartasun-gailurik ez duten inguruneetan (adibidez, Cloudflare Workers), erregistratu ostalariaren ausartasun-iturria abiaraztean:

```moonbit
// Injekta ostalariak eskainitako kriptografia-mailako byte ausartu sortzailea
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## Interfazeen deskribapena

### Laburpen- eta autentifikazio-algoritmoak

- `sha256(data)` / `sha256_hex(data)`: SHA-256 kalkulatzen du, jatorrizko byteetan edo kate hexadecimalan
- `sha1(data)` / `sha1_hex(data)`: SHA-1 kalkulatzen du, jatorrizko byteetan edo kate hexadecimalan (adibidez, laburpenen egiaztapenerako eta eskuko esku-hartzeetarako)
- `hmac_sha256(key, msg)`: HMAC-SHA256 mezuaren autentifikazio-kodea kalkulatzen du
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`: PBKDF2-HMAC-SHA256 gakoa deribatzen du
- `md5(data)` / `md5_hex(data)`: MD5 laburpena kalkulatzen du, PostgreSQLko MD5 autentifikazio tradizionalerako
- `constant_time_eq(a, b)`: Luzera finkoko byte-zatiak denbora konstantean konparatzen ditu

### Kodetzea eta ausartasun segurua

- `hex_encode(data)` / `hex_decode(str)`: Hexadecimalen kodetzea (letra xeheak) eta luzera bikoitia izan behar duen ASCII kate hexadecimalaren deskodetzea; formatu okerra bada `CryptoError` jaurten du
- `base64_encode(data)` / `base64_decode(str)`: Base64 estandarraren kodetzea eta deskodetzea; formatu okerra bada `CryptoError` jaurten du
- `base64url_encode(data)` / `base64url_decode(str)`: Betetze-ikurrarik gabeko URL-seguruko Base64 (RFC 4648) kodetzea eta deskodetzea; azken bitek egiaztatzen ditu eta sarrera okerra bada `CryptoError` jaurten du
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`: Byte ausartu seguruak eskuratzeko, ausartasun-iturri pertsonalizatuen soketak erregistratzeko eta gaur egungo inguruneak CSPRNG erabilgarria duen egiaztatzeko

Iturburu-kodea eta unitate-probak [crypto](https://github.com/anydb-run/api/tree/main/crypto) diren.
