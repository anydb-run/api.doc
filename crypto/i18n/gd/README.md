# crypto

Leabharlann chun phrìomh-eileamaidean crioptachaidh agus leudachadh bytes air thuaiream, air a cur an gnìomh gu tur ann am MoonBit, a’ toirt taic do chinn-uidhe Native agus Wasm-GC, gun eisimeileachd air ceanglaichean crioptachaidh a tha togte a-steach don àrainneachd-ruith.

Tha e a’ còmhdach SHA-256, SHA-1, HMAC-SHA256, PBKDF2-HMAC-SHA256, MD5 agus coimeas ùine-chunbhalach, a’ coinneachadh ri feumalachdan dearbhaidh PostgreSQL SCRAM-SHA-256 / MD5 agus còdachadh dùmhail; air an taobh Native, thèid bytes air thuaiream a leughadh bho thùs entropy an t-siostaim tro eadar-aghaidh crioptachaidh na h-àrd-ùrlair, agus ann an àrainneachdan Wasm-GC mar Cloudflare Workers, faodar tùs air thuaiream an òist a chur a-steach tro ghèig.

## Eisimpleir cleachdaidh

Cuir a-steach ann am `moon.pkg`:

```moonbit
import {
  "anydb/api/crypto",
}
```

Coimhead dùmhail teachdaireachd, dèan tarraing iuchair agus dearbhadh ùine-chunbhalach:

```moonbit
// Coimhead dùmhail SHA-256 agus HMAC-SHA256
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// Dèan tarraing iuchair PBKDF2 a rèir riaghailtean SCRAM-SHA-256
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// Cleachd coimeas ùine-chunbhalach gus slighe-taobh ùine a sheachnadh
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

Ann an àrainneachd gun uidheamachd air thuaiream an t-siostaim-obrach (mar Cloudflare Workers), clàraich tùs air thuaiream an òist aig tòiseachadh:

```moonbit
// Cuir a-steach gineadair bytes air thuaiream aig ìre crioptachaidh a bheir an òist seachad
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## Mìneachadh eadar-aghaidh

### Algoritmean dùmhail agus dearbhaidh

- `sha256(data)` / `sha256_hex(data)`: Coimhead dùmhail SHA-256 air bytes tùsail no air sreang heicseadecimail
- `sha1(data)` / `sha1_hex(data)`: Coimhead dùmhail SHA-1 air bytes tùsail no air sreang heicseadecimail (mar shùil-sgrùdaidh dùmhail sgriobt agus coimpiutadh làmh-shàthaidh)
- `hmac_sha256(key, msg)`: Coimhead còd dearbhaidh teachdaireachd HMAC-SHA256
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`: Coimhead iuchair air a tharrainn
- `md5(data)` / `md5_hex(data)`：obraicheas e suim MD5, airson dearbhadh MD5 traidiseanta PostgreSQL
- `constant_time_eq(a, b)`：coimeas cunbhalach-ùine air sleamhnadan bhìotan le fad cunbhalach

### Còdachadh agus suaimhneas tèarainte

- `hex_encode(data)` / `hex_decode(str)`：còdachadh heicseadecimail beag-litreach agus de-chòdachadh heicseadecimail ASCII le fad cothromach ciorram, a' cur `CryptoError` ma tha an cruth neo-dhligheach
- `base64_encode(data)` / `base64_decode(str)`：còdachadh is de-chòdachadh Base64 stannardach, a' cur `CryptoError` ma tha mearachd anns an cruth
- `base64url_encode(data)` / `base64url_decode(str)`：còdachadh is de-chòdachadh Base64 tèarainte do URL gun lìonadh (RFC 4648), a' dearbhadh na bhitn a' deireadh agus a' cur `CryptoError` air ion-chur neo-dhligheach
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`：gheibh e bhìotan suaimhneach tèarainte, clàraichidh e casg suaimhneis gnàthaichte, agus nì e sgrùdadh a bheil CSPRNG rim faighinn san àrainneachd làithreach

Faodar an t-còd tùsail is na deuchainnean aonad a lorg ann an [crypto](https://github.com/anydb-run/api/tree/main/crypto)。
