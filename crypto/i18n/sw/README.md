# crypto

Maktaba ya vitu vya msingi vya usimbaji na kuzalisha byte nasibu iliyotekelezwa kwa MoonBit pekee, ikiunga mkono malengo ya Native na Wasm-GC bila kutegemea viungio vya usimbaji vilivyojengewa ndani ya mazingira ya utekelezaji.

Inajumuisha SHA-256, SHA-1, HMAC-SHA256, PBKDF2-HMAC-SHA256, MD5 na ulinganishaji wa muda thabiti, hivyo kukidhi mahitaji ya uthibitishaji wa PostgreSQL SCRAM-SHA-256 / MD5 na uwekaji msimbo wa michanganyiko; kwa byte nasibu, toleo la Native huingilia chanzo cha entropia cha mfumo kupitia vifaa vya usimbaji vya jukwaa, huku mazingira ya Wasm-GC kama vile Cloudflare Workers yakipata chanzo cha nasibu cha mwenyeji kupitia hook.

## Mfano wa matumizi

Ingiza katika `moon.pkg`:

```moonbit
import {
  "anydb/api/crypto",
}
```

Hesabu mchango wa ujumbe, futa utengenezaji wa ufunguo na fanya ukaguzi wa muda thabiti:

```moonbit
// Hesabu michanganyiko ya SHA-256 na HMAC-SHA256
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// Fanya utengenezaji wa ufunguo wa PBKDF2 kwa kanuni za SCRAM-SHA-256
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// Tumia ulinganishaji wa muda thabiti kuepuka mashambulizi ya njia ya muda
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

Katika mazingira yasiyo na kifaa cha nasibu cha mfumo wa uendeshaji (kama vile Cloudflare Workers), jaza chanzo cha nasibu cha mwenyeji wakati wa kuanza:

```moonbit
// Ingiza kizalishaji cha byte nasibu cha kiwango cha usimbaji kinachotolewa na mwenyeji
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## Maelezo ya vifaa

### Algoritimu za michanganyiko na uthibitishaji

- `sha256(data)` / `sha256_hex(data)`: Hesabu SHA-256 ya byte asili au mstari wa hexadecimal
- `sha1(data)` / `sha1_hex(data)`: Hesabu SHA-1 ya byte asili au mstari wa hexadecimal (kwa mfano, ukaguzi wa michanganyiko ya skripti na hesabu za kukamilisha mkutano)
- `hmac_sha256(key, msg)`: Hesabu msimbo wa uthibitishaji wa ujumbe wa HMAC-SHA256
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`: Hesabu ufunguo uliotokana wa PBKDF2-HMAC-SHA256
- `md5(data)` / `md5_hex(data)`: Hesabu mchango wa MD5 kwa ajili ya uthibitishaji wa jadi wa PostgreSQL MD5
- `constant_time_eq(a, b)`: Linganisha vipande vya byte vya urefu thabiti kwa muda thabiti

### Uwekaji msimbo na nasibu salama

- `hex_encode(data)` / `hex_decode(str)`: Uwekaji msimbo wa hexadecimal kwa herufi ndogo na utafsiri wa hexadecimal ya ASCII yenye urefu sawa wa herufi mbili; ipe `CryptoError` ikiwa muundo si sahihi
- `base64_encode(data)` / `base64_decode(str)`: Uwekaji msimbo na utafsiri sanifu wa Base64; ipe `CryptoError` ikiwa muundo si sahihi
- `base64url_encode(data)` / `base64url_decode(str)`: Uwekaji msimbo na utafsiri wa Base64 salama kwa URL bila kujaza (RFC 4648); hakikisha biti za mwisho na ipe `CryptoError` ikiwa ingizo si halali
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`: Pata byte nasibu salama, jaza hook ya chanzo cha nasibu kilichobinafsishwa, na angalia ikiwa mazingira ya sasa yana CSPRNG inayopatikana

Msimbo chanzo na majaribio ya vipimo yako katika [crypto](https://github.com/anydb-run/api/tree/main/crypto).
