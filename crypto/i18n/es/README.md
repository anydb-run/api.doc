# crypto

Biblioteca de primitivas criptográficas y expansión de bytes aleatorios implementada íntegramente en MoonBit, compatible tanto con objetivos Native como Wasm-GC, sin necesidad de depender de vinculaciones criptográficas integradas en el tiempo de ejecución.

Cubre SHA-256, SHA-1, HMAC-SHA256, PBKDF2-HMAC-SHA256, MD5 y comparación de tiempo constante, cumpliendo con los requisitos de autenticación SCRAM-SHA-256 / MD5 de PostgreSQL y de codificación de resúmenes; en el lado Native, los bytes aleatorios se obtienen mediante las interfaces criptográficas de la plataforma para acceder a la fuente de entropía del sistema, mientras que en entornos de alojamiento Wasm-GC como Cloudflare Workers, se puede inyectar una fuente de aleatoriedad del host mediante hooks.

## Ejemplos de uso

Importar en `moon.pkg`:

```moonbit
import {
  "anydb/api/crypto",
}
```

Calcular resúmenes de mensajes, derivar claves y realizar comparaciones de tiempo constante:

```moonbit
// Calcular resúmenes SHA-256 y HMAC-SHA256
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// Ejecutar la derivación de claves PBKDF2 según las reglas de SCRAM-SHA-256
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// Usar comparación de tiempo constante para evitar canales laterales basados en temporización
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

En entornos sin dispositivos de aleatoriedad del sistema operativo (como Cloudflare Workers), registrar la fuente de aleatoriedad del host durante el inicio:

```moonbit
// Inyectar un generador de bytes aleatorios de nivel criptográfico proporcionado por el host
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## Documentación de la interfaz

### Algoritmos de resumen y autenticación

- `sha256(data)` / `sha256_hex(data)`: calculan el SHA-256 en bytes brutos o como cadena hexadecimal
- `sha1(data)` / `sha1_hex(data)`: calculan el SHA-1 en bytes brutos o como cadena hexadecimal (por ejemplo, para verificación de resúmenes de scripts y cálculos de handshake)
- `hmac_sha256(key, msg)`: calculan el código de autenticación de mensajes HMAC-SHA256
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`: calculan la clave derivada mediante PBKDF2-HMAC-SHA256
- `md5(data)` / `md5_hex(data)`: calculan el resumen MD5 para su uso en la autenticación MD5 tradicional de PostgreSQL
- `constant_time_eq(a, b)`: comparación de tiempo constante de dos slices de bytes de longitud fija

### Codificación y aleatoriedad segura

- `hex_encode(data)` / `hex_decode(str)`: codifican en hexadecimal en minúsculas y decodifican cadenas ASCII hexadecimales de longitud par estrictamente; si el formato es inválido, lanzan `CryptoError`
- `base64_encode(data)` / `base64_decode(str)`: codifican y decodifican en Base64 estándar; si el formato es incorrecto, lanzan `CryptoError`
- `base64url_encode(data)` / `base64url_decode(str)`: codifican y decodifican en Base64 URL-safe sin relleno (RFC 4648); verifican los bits finales y lanzan `CryptoError` ante entradas inválidas
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`: obtienen bytes aleatorios seguros, registran un hook para una fuente de aleatoriedad personalizada y comprueban si el entorno actual dispone de un CSPRNG disponible

El código fuente y las pruebas unitarias se encuentran en [crypto](https://github.com/anydb-run/api/tree/main/crypto).
