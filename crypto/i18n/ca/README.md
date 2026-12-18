# crypto

Biblioteca de primitives criptogràfiques i de bytes aleatoris implementada íntegrament en MoonBit, compatible amb objectius Native i Wasm-GC, sense dependre de vinculacions criptogràfiques integrades en el temps d'execució.

Cobreix SHA-256, SHA-1, HMAC-SHA256, PBKDF2-HMAC-SHA256, MD5 i comparació a temps constant, satisfent l'autenticació SCRAM-SHA-256 / MD5 de PostgreSQL i les necessitats de codificació de resums; els bytes aleatoris a l'entorn Native es llegeixen de la font d'entropia del sistema mitjançant interfícies criptogràfiques de plataforma, mentre que en entorns d'acollida Wasm-GC com Cloudflare Workers es pot injectar la font aleatòria de l'acollidor mitjançant hooks.

## Exemples d'ús

Inclogueu-lo a `moon.pkg`:

```moonbit
import {
  "anydb/api/crypto",
}
```

Calculeu el resum del missatge, deriveu claus i efectueu una comprovació a temps constant:

```moonbit
// Calculeu els resums SHA-256 i HMAC-SHA256
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// Executeu la derivació de clau PBKDF2 segons les regles de SCRAM-SHA-256
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// Utilitzeu la comparació a temps constant per evitar canals laterals basats en temporització
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

En entorns sense dispositius aleatoris del sistema operatiu (com Cloudflare Workers), registreu la font aleatòria de l'acollidor durant l'inici:

```moonbit
// Injecteu el generador de bytes aleatoris de nivell criptogràfic proporcionat per l'acollidor
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## Documentació de les interfícies

### Algoritmes de resum i autenticació

- `sha256(data)` / `sha256_hex(data)`: calcula el SHA-256 en bytes bruts o com a cadena hexadecimal
- `sha1(data)` / `sha1_hex(data)`: calcula el SHA-1 en bytes bruts o com a cadena hexadecimal (per exemple, per a la comprovació de resums d'scripts i càlculs de handshake)
- `hmac_sha256(key, msg)`: calcula el codi d'autenticació de missatges HMAC-SHA256
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`: calcula la clau derivada mitjançant PBKDF2-HMAC-SHA256
- `md5(data)` / `md5_hex(data)`: calcula el resum MD5, destinat a l'autenticació MD5 tradicional de PostgreSQL
- `constant_time_eq(a, b)`: comparació a temps constant de talls de bytes de longitud fixa

### Codificació i aleatorietat segura

- `hex_encode(data)` / `hex_decode(str)`: codificació hexadecimal en minúscules i descodificació de cadenes hexadecimals ASCII de longitud estrictament parella; llança `CryptoError` si el format és invàlid
- `base64_encode(data)` / `base64_decode(str)`: codificació i descodificació Base64 estàndard; llança `CryptoError` si el format és incorrecte
- `base64url_encode(data)` / `base64url_decode(str)`: codificació i descodificació Base64 segura per a URL i sense farciment (RFC 4648); comprova els bits finals i llança `CryptoError` en cas d'entrada invàlida
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`: obté bytes aleatoris segurs, registra un hook personalitzat de font aleatòria i comprova si l'entorn actual disposa d'un CSPRNG disponible

El codi font i les proves unitàries es troben a [crypto](https://github.com/anydb-run/api/tree/main/crypto).
