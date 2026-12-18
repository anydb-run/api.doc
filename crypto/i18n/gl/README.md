# crypto

Biblioteca de primitivas criptográficas e expansión de bytes aleatorios implementada integramente en MoonBit, compatible tanto co obxectivo Native como co Wasm-GC, sen necesidade de depender de ligazóns criptográficas integradas no tempo de execución.

Cubre SHA-256, SHA-1, HMAC-SHA256, PBKDF2-HMAC-SHA256, MD5 e comparación en tempo constante, satisfaciendo as necesidades de autenticación PostgreSQL SCRAM-SHA-256 / MD5 e de codificación de resumos; os bytes aleatorios léense no lado Native mediante as interfaces criptográficas da plataforma para acceder á fonte de entropía do sistema, mentres que en entornos de aloxamento Wasm-GC como Cloudflare Workers pode inxectarse unha fonte aleatoria do anfitrión mediante ganchos.

## Exemplos de uso

Importar en `moon.pkg`:

```moonbit
import {
  "anydb/api/crypto",
}
```

Calcular resumos de mensaxes, derivar claves e realizar comprobacións en tempo constante:

```moonbit
// Calcular resumos SHA-256 e HMAC-SHA256
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// Executar a derivación de claves PBKDF2 segundo as regras de SCRAM-SHA-256
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// Empregar a comparación en tempo constante para evitar canles laterais temporais
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

En entornos sen dispositivos aleatorios do sistema operativo (como Cloudflare Workers), rexistrar a fonte aleatoria do anfitrión durante a inicialización:

```moonbit
// Inxectar un xerador de bytes aleatorios de nivel criptográfico proporcionado polo anfitrión
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## Descrición das interfaces

### Algoritmos de resumo e autenticación

- `sha256(data)` / `sha256_hex(data)`: calcular o resumo SHA-256 en bytes brutos ou como cadea hexadecimal
- `sha1(data)` / `sha1_hex(data)`: calcular o resumo SHA-1 en bytes brutos ou como cadea hexadecimal (por exemplo, para a comprobación de resumos de scripts e os cálculos do aperto de mans)
- `hmac_sha256(key, msg)`: calcular o código de autenticación de mensaxes HMAC-SHA256
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`: calcular a clave derivada mediante PBKDF2-HMAC-SHA256
- `md5(data)` / `md5_hex(data)`: calcular o resumo MD5 para a autenticación tradicional MD5 de PostgreSQL
- `constant_time_eq(a, b)`: comparación en tempo constante de dous cortes de bytes de lonxitude fixa

### Codificación e aleatoriedade segura

- `hex_encode(data)` / `hex_decode(str)`: codificación hexadecimal en minúsculas e descodificación estrita de hexadecimais ASCII de lonxitude par; se o formato é inválido, lánzase `CryptoError`
- `base64_encode(data)` / `base64_decode(str)`: codificación e descodificación Base64 estándar; se o formato é incorrecto, lánzase `CryptoError`
- `base64url_encode(data)` / `base64url_decode(str)`: codificación e descodificación Base64 segura para URL sen recheo (RFC 4648); compróbananse os bits finais e, ante entradas inválidas, lánzase `CryptoError`
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`: obter bytes aleatorios seguros, rexistrar un gancho para unha fonte aleatoria personalizada e comprobar se o entorno actual dispón dun CSPRNG dispoñible

O código fonte e as probas unitarias atópanse en [crypto](https://github.com/anydb-run/api/tree/main/crypto).
