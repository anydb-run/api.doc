# crypto

O bibliotecă de extensie pentru primitive criptografice și octeți aleatorii, implementată integral în MoonBit, care suportă simultan țintele Native și Wasm-GC, fără a necesita legături criptografice integrate în timpul de rulare.

Acoperă SHA-256, SHA-1, HMAC-SHA256, PBKDF2-HMAC-SHA256, MD5 și comparația în timp constant, îndeplinind cerințele de autentificare PostgreSQL SCRAM-SHA-256 / MD5, precum și cele de codificare a rezumatelor; pe partea Native, octeții aleatorii sunt generați prin citirea sursei de entropie a sistemului pe interfața criptografică a platformei, iar în medii gazdă Wasm-GC precum Cloudflare Workers, sursa aleatorie a gazdei poate fi injectată prin hook-uri.

## Exemplu de utilizare

Importați în `moon.pkg`:

```moonbit
import {
  "anydb/api/crypto",
}
```

Calculați rezumatul mesajului, derivați cheia și efectuați o verificare în timp constant:

```moonbit
// Calculează rezumatele SHA-256 și HMAC-SHA256
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// Execută derivarea cheii PBKDF2 conform regulilor SCRAM-SHA-256
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// Utilizează comparația în timp constant pentru a preveni canalele laterale bazate pe timp
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

În medii fără dispozitive aleatorii de sistem de operare (cum ar fi Cloudflare Workers), înregistrați sursa aleatorie a gazdei la pornire:

```moonbit
// Injectează generatorul de octeți aleatorii de nivel criptografic furnizat de gazdă
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## Descrierea interfețelor

### Algoritmi de rezumat și autentificare

- `sha256(data)` / `sha256_hex(data)`: calculează SHA-256 pentru octeți bruți sau pentru un șir hexazecimal
- `sha1(data)` / `sha1_hex(data)`: calculează SHA-1 pentru octeți bruți sau pentru un șir hexazecimal (de exemplu, pentru verificarea rezumatelor de script și calculul handshake-ului)
- `hmac_sha256(key, msg)`: calculează codul de autentificare a mesajului HMAC-SHA256
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`: calculează cheia derivată PBKDF2-HMAC-SHA256
- `md5(data)` / `md5_hex(data)`: calculează rezumatul MD5, utilizat pentru autentificarea tradițională MD5 din PostgreSQL
- `constant_time_eq(a, b)`: compară în timp constant două felii de octeți de lungime fixă

### Codificare și aleatoriu securizat

- `hex_encode(data)` / `hex_decode(str)`: codificare hexazecimală cu litere mici și, respectiv, decodare hexazecimală ASCII cu lungime pară strictă; în caz de format invalid, aruncă `CryptoError`
- `base64_encode(data)` / `base64_decode(str)`: codificare și decodificare Base64 standard; în caz de format invalid, aruncă `CryptoError`
- `base64url_encode(data)` / `base64url_decode(str)`: codificare și decodificare Base64 URL-safe fără umplere (RFC 4648); validează biții finali și aruncă `CryptoError` la intrare invalidă
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`: obține octeți aleatorii securizați, înregistrează un hook pentru o sursă aleatorie personalizată și, respectiv, verifică dacă mediul curent dispune de un CSPRNG disponibil

Codul sursă și testele unitare se găsesc în [crypto](https://github.com/anydb-run/api/tree/main/crypto).
