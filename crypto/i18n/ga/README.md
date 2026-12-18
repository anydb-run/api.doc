# crypto

Leabharlann leibhéal criptéimeachta is sintiúis beart randamacha curtha i gcrích go hiomlán in MoonBit, a thacaíonn le spriocanna Native agus Wasm-GC araon, gan bhrath ar nascadh criptéimeachta ionsuite sa rúnaimh.

Clúdaíonn sí SHA-256, SHA-1, HMAC-SHA256, PBKDF2-HMAC-SHA256, MD5 agus comparáid thairis-am, ag comhlíonadh riachtanais fhíorúcháin PostgreSQL SCRAM-SHA-256 / MD5 agus códú achoimre; ar an taobh Native, léitear bearta randamacha ó fhoinse entróipeach an chórais trí chomhéadan criptéimeachta an ardáin, agus i dtimpeallachtaí óstála Wasm-GC amhail Cloudflare Workers is féidir foinse randamach an óstach a instealladh trí chreach.

## Sampla úsáide

I `moon.pkg`, cuir isteach:

```moonbit
import {
  "anydb/api/crypto",
}
```

Ríomh achoimrí teachtaireachta, díorthaigh eochracha agus déan fíorú tairis-am:

```moonbit
// Ríomh achoimrí SHA-256 agus HMAC-SHA256
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// Déan díorthú eochrach PBKDF2 de réir rialacha SCRAM-SHA-256
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// Bain úsáid as comparáid thairis-am chun seoltaí fo-thráth a sheachaint
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

I dtimpeallachtaí gan ghléas randamach córais oibriúcháin (amhail Cloudflare Workers), cláraigh foinse randamach an óstach ag an tosú:

```moonbit
// Insteall gineadóir beart randamach leibhéal criptéimeachta arna soláthar ag an óstach
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## Sonraíocht an chomhéadain

### Algartaim achoimrí agus fíorúcháin

- `sha256(data)` / `sha256_hex(data)`: ríomh bearta bunaidh SHA-256 nó stringeanna heicseadeciméadacha
- `sha1(data)` / `sha1_hex(data)`: ríomh bearta bunaidh SHA-1 nó stringeanna heicseadeciméadacha (mar shampla, fíorú achoimre scripteanna agus ríomh láimhshláinte)
- `hmac_sha256(key, msg)`: ríomh cód fíorúcháin teachtaireachta HMAC-SHA256
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`: ríomh eochair dhíorthaithe PBKDF2-HMAC-SHA256
- `md5(data)` / `md5_hex(data)`: ríomh achoimre MD5 le haghaidh fíorúcháin MD5 thraidisiúnta PostgreSQL
- `constant_time_eq(a, b)`: comparáid thairis-am idir sleamhnáin bhearta de fhad chothrom

### Códú agus randamacht shábháilte

- `hex_encode(data)` / `hex_decode(str)`: códú heicseadeciméadach in litreacha beaga agus díchódú heicseadeciméadach ASCII de fhaid chodánach docht; má tá an fhoirm neamhbhailí, scaoiltear `CryptoError`
- `base64_encode(data)` / `base64_decode(str)`: códú agus díchódú caighdeánach Base64; má tá botún foirme, scaoiltear `CryptoError`
- `base64url_encode(data)` / `base64url_decode(str)`: códú agus díchódú Base64 sábháilte URL gan líontán (RFC 4648); deimhnítear na bití deireanacha agus scaoiltear `CryptoError` ar ionchur neamhbhailí
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`: faighe bearta randamacha sábháilte, cláraigh creach foinse randamach saincheaptha, agus seiceáil an bhfuil CSPRNG inúsáidte sa timpeallacht reatha

Feictear an foinsechód agus na tástálacha aonaid in [crypto](https://github.com/anydb-run/api/tree/main/crypto).
