# crypto

Llyfrgell estyniad amgryptio a bytedau ar hap a weithredir yn llwyr mewn MoonBit, sy'n cefnogi nodau Native a Wasm-GC heb ddibynnu ar rhyngosodiadau amgryptio fewnol y rhaglen waith.

Mae'n cwmpasu SHA-256, SHA-1, HMAC-SHA256, PBKDF2-HMAC-SHA256, MD5 a chymhariaeth amser cyson, gan fodloni gofynion dilysu PostgreSQL SCRAM-SHA-256 / MD5 a chodio crynodebau; ar y plât Native, darllennir ffynonellau entropi'r system drwy rhyngosodiadau amgryptio'r platfform, tra mewn amgylcheddau gwestei Wasm-GC fel Cloudflare Workers, gellir mewnosod ffynhonnell hap y gwestei drwy hwgiau.

## Enghreifftiau o ddefnydd

Yn `moon.pkg`, ychwanegwch:

```moonbit
import {
  "anydb/api/crypto",
}
```

Cyfrifwch grynodiadau negeseuon, deilliwch allweddi a gwnewch ddilysiad amser cyson:

```moonbit
// Cyfrifwch grynodiadau SHA-256 a HMAC-SHA256
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// Gweithredwch ddeilliad allwed PBKDF2 yn unol â rheolau SCRAM-SHA-256
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// Defnyddiwch gymhariaeth amser cyson i osgoi sianel ochr amser
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

Mewn amgylcheddau heb ddyfais hap system weithredol (fel Cloudflare Workers), cofrestrwch ffynhonnell hap y gwestei wrth gychwyn:

```moonbit
// Mewnosodwch genhedlydd bytedau amgryptio ar hap a ddarperir gan y gwestei
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## Esboniad o'r rhyngosodiadau

### Algorithmau crynodebau a dilysu

- `sha256(data)` / `sha256_hex(data)`：Cyfrifwch grynodiad SHA-256 mewn bytedau gwreiddiol neu ddynodiad hexadecimal
- `sha1(data)` / `sha1_hex(data)`：Cyfrifwch grynodiad SHA-1 mewn bytedau gwreiddiol neu ddynodiad hexadecimal (er enghraifft, dilysu crynodeb sgript a chyfrifo llawsgro)
- `hmac_sha256(key, msg)`：Cyfrifwch god dilysu neges HMAC-SHA256
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`：Cyfrifwch yr allwed ddeilliad PBKDF2-HMAC-SHA256
- `md5(data)` / `md5_hex(data)`：Cyfrifwch grynodiad MD5 ar gyfer dilysu MD5 traddodiadol PostgreSQL
- `constant_time_eq(a, b)`：Cymharu darnau bytedau o hyd cyson mewn amser cyson

### Codio a hap diogel

- `hex_encode(data)` / `hex_decode(str)`：Codio hexadecimal mân-llythrennau a dadcodi dynodiad hexadecimal ASCII â hyd par cywir; os yw'r fformat yn anghywir, taflir `CryptoError`
- `base64_encode(data)` / `base64_decode(str)`：Codio a dadcodio Base64 safonol; os yw'r fformat yn anghywir, taflir `CryptoError`
- `base64url_encode(data)` / `base64url_decode(str)`：Codio a dadcodio Base64 diogel i URL heb atodiad (RFC 4648); gwiriwch y bitiau olaf ac os yw'r mewnbwn yn anghywir, taflir `CryptoError`
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`：Cael bytedau diogel ar hap, cofrestru hwg ffynhonnell hap ar gyfer, a gwirio a oes CSPRNG ar gael yn yr amgylchedd presennol

Mae'r cod ffynhonnell a'r profion uned ar gael yn [crypto](https://github.com/anydb-run/api/tree/main/crypto).
