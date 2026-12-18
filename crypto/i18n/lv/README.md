# crypto

Tīrā MoonBit izstrādāta šifrēšanas primitīvu un nejaušu baitu paplašinājumu bibliotēka, kas atbalsta gan Native, gan Wasm-GC mērķus, neizmantojot izpildes laika iekļautos kriptogrāfijas saites.

Aptver SHA-256, SHA-1, HMAC-SHA256, PBKDF2-HMAC-SHA256, MD5 un konstanta laika salīdzināšanu, nodrošinot PostgreSQL SCRAM-SHA-256 / MD5 autentifikāciju un kopsavilkuma kodēšanas vajadzības; nejaušus baitus Native platformā lasa no sistēmas entropijas avota, izmantojot platformas kriptogrāfijas saskarni, savukārt Wasm-GC saimniekvidēs, piemēram, Cloudflare Workers, saimnieka nejaušības avotu var ievadīt, izmantojot āķi.

## Lietošanas piemērs

Ieviest failā `moon.pkg`:

```moonbit
import {
  "anydb/api/crypto",
}
```

Aprēķināt ziņojuma kopsavilkumu, atslēgas atvasināšanu un veikt konstanta laika pārbaudi:

```moonbit
// Aprēķināt SHA-256 un HMAC-SHA256 kopsavilkumus
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// Saskaņā ar SCRAM-SHA-256 noteikumiem izpildīt PBKDF2 atslēgas atvasināšanu
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// Izmantot konstanta laika salīdzināšanu, lai izvairītos no laika kanāla sānu uzbrukumiem
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

Vidēs bez operētājsistēmas nejaušības ierīces (piemēram, Cloudflare Workers) palaišanas laikā reģistrēt saimnieka nejaušības avotu:

```moonbit
// Ievadīt saimnieka nodrošinātu kriptogrāfijas līmeņa nejaušu baitu ģeneratoru
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## Saskarnes apraksts

### Kopsavilkumu un autentifikācijas algoritmi

- `sha256(data)` / `sha256_hex(data)`: aprēķina SHA-256 sākotnējus baitus vai heksadecimālo virkni
- `sha1(data)` / `sha1_hex(data)`: aprēķina SHA-1 sākotnējus baitus vai heksadecimālo virkni (piemēram, skriptu kopsavilkuma pārbaudei un saskarsmes sākuma aprēķiniem)
- `hmac_sha256(key, msg)`: aprēķina HMAC-SHA256 ziņojuma autentifikācijas kodu
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`: aprēķina PBKDF2-HMAC-SHA256 atvasināto atslēgu
- `md5(data)` / `md5_hex(data)`: aprēķina MD5 kopsavilkumu PostgreSQL tradicionālajai MD5 autentifikācijai
- `constant_time_eq(a, b)`: konstanta garuma baitu šķēļu salīdzināšana konstantā laikā

### Kodēšana un droši nejauši dati

- `hex_encode(data)` / `hex_decode(str)`: mazo burtu heksadecimālā kodēšana un stingra pāra garuma ASCII heksadecimālās virknes dekodēšana; pie nepareiza formāta tiek izmests `CryptoError`
- `base64_encode(data)` / `base64_decode(str)`: standarta Base64 kodēšana un dekodēšana; pie kļūdaina formāta tiek izmests `CryptoError`
- `base64url_encode(data)` / `base64url_decode(str)`: bez papildinājuma URL droša Base64 (RFC 4648) kodēšana un dekodēšana; pārbauda pēdējos bitus un pie nepareizas ievades tiek izmests `CryptoError`
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`: iegūst drošus nejaušus baitus, reģistrē pielāgotu nejaušības avota āķi un pārbauda, vai pašreizējā vidē ir pieejams CSPRNG

Ieprogrammējuma kods un vienības testi atrodami šeit: [crypto](https://github.com/anydb-run/api/tree/main/crypto).
