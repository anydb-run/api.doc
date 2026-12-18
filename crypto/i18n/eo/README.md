# crypto

Kriptografia primitiva kaj hazarda-bajta etendobiblioteko, plene realigita per MoonBit, subtenanta kaj Native-kaj Wasm-GC-celojn, sen dependeco de enkonstruitaj kriptografiaj ligiloj de la rultempo.

Kovras SHA-256, SHA-1, HMAC-SHA256, PBKDF2-HMAC-SHA256, MD5 kaj komparon kun konstanta tempo, plenumante la bezonojn de PostgreSQL pri SCRAM-SHA-256 / MD5-identigo kaj resuma kodado; hazardaj bajtoj estas legataj per platformaj kriptografiaj interfacoj de la sistema entropifonto en Native, dum en Wasm-GC-hostaj medioj kiel Cloudflare Workers ili povas esti injektitaj per hokoj al la hosta hazardfonto.

## Ekzemploj de uzo

Enkonduku en `moon.pkg`：

```moonbit
import {
  "anydb/api/crypto",
}
```

Kalkulu mesaĝresumon, derivu ŝlosilon kaj faru komparon kun konstanta tempo：

```moonbit
// Kalkulu resumojn SHA-256 kaj HMAC-SHA256
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// Efektigu derivadon de ŝlosilo per PBKDF2 laŭ la reguloj de SCRAM-SHA-256
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// Uzadu komparon kun konstanta tempo por eviti tempajn flankkanalojn
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

En medioj sen hazardaparato de la operaciumo（ekzemple Cloudflare Workers）, registru la hostan hazardfonton ĉe starto：

```moonbit
// Injektu kriptografian generilon de hazardaj bajtoj provizitan de la hosto
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## Interfaca priskribo

### Resumaj kaj identigaj algoritmoj

- `sha256(data)` / `sha256_hex(data)`：kalkulu SHA-256-resumon kiel originalajn bajtojn aŭ kiel dek sesdekuman ĉenon
- `sha1(data)` / `sha1_hex(data)`：kalkulu SHA-1-resumon kiel originalajn bajtojn aŭ kiel dek sesdekuman ĉenon（ekzemple por resuma kontrolado de skriptoj kaj kalkulado de manŝakado）
- `hmac_sha256(key, msg)`：kalkulu HMAC-SHA256-mesaĝan aŭtentigan kodon
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`：kalkulu derivitan ŝlosilon per PBKDF2-HMAC-SHA256
- `md5(data)` / `md5_hex(data)`：kalkulu MD5-resumon por tradicia MD5-identigo de PostgreSQL
- `constant_time_eq(a, b)`：komparu bajtajn tranĉaĵojn de konstanta longo kun konstanta tempo

### Kodado kaj sekura hazardeco

- `hex_encode(data)` / `hex_decode(str)`：minuskla dek sesdekuma kodado kaj strikte parlonga ASCII-deksesdekuma malkodado; ĉe nevalida formato eligu `CryptoError`
- `base64_encode(data)` / `base64_decode(str)`：norma Base64-kodado kaj -malkodado; ĉe erara formato eligu `CryptoError`
- `base64url_encode(data)` / `base64url_decode(str)`：senpleniga URL-sekura Base64（RFC 4648）por kodado kaj malkodado; kontrolu la finajn bitojn kaj ĉe nevalida enigaĵo eligu `CryptoError`
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`：akiru sekurajn hazardajn bajtojn, registru hokon por propra hazardfonto kaj kontrolu, ĉu la nuna medio disponas pri uzebla CSPRNG

La fontkodo kaj unuaj testoj troviĝas ĉe [crypto](https://github.com/anydb-run/api/tree/main/crypto).
