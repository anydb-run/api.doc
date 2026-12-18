# crypto

ក្រុម library គោល cryptographiques និងការពង្រីកបៃតចៃដន្យ ដែលអនុវត្តទាំងស្រុងដោយ MoonBit ដោយគាំទ្រទាំងគោលដៅ Native និង Wasm-GC ដោយមិនចាំបាច់ពឹងផ្អែកលើការភ្ជាប់ cryptographiques ដែលបានបញ្ចូលជាស្រាប់ក្នុង runtime។

គ្របដណ្ដប់ SHA-256, SHA-1, HMAC-SHA256, PBKDF2-HMAC-SHA256, MD5 និងការប្រៀបធៀបក្នុងពេលថេរ ដើម្បីបំពេញតម្រូវការផ្គង់អត្តសញ្ញាណ PostgreSQL SCRAM-SHA-256 / MD5 និងការអ៊ិនកូដសរុបសេវា; បៃតចៃដន្យក្នុងផ្នែក Native អានប្រភព entropie របស់ប្រព័ន្ធតាមរយៈចំណុចប្រទាក់ cryptographiques របស់វេទិកា ខណៈក្នុងបរិយាកាស host Wasm-GC ដូចជា Cloudflare Workers អាចបញ្ចូលប្រភពចៃដន្យរបស់ host តាមរយៈ hook។

## ឧទាហរណ៍ប្រើប្រាស់

នាំចូលក្នុង `moon.pkg`៖

```moonbit
import {
  "anydb/api/crypto",
}
```

គណនាសរុបសារ បង្កើតសោក្លិក និងធ្វើការផ្ទៀងផ្ទាត់ក្នុងពេលថេរ៖

```moonbit
// គណនាសរុប SHA-256 និង HMAC-SHA256
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// អនុវត្តការបង្កើតសោក្លិក PBKDF2 តាមច្បាប់ SCRAM-SHA-256
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// ប្រើការប្រៀបធៀបក្នុងពេលថេរដើម្បីជៀសវាងឆានែលផ្លូវរងពេលវេលា (timing side-channel)
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

ក្នុងបរិយាកាសដែលគ្មានឧបករណ៍ចៃដន្យរបស់ប្រព័ន្ធប្រតិបត្តិការ (ដូចជា Cloudflare Workers) ចុះឈ្មោះប្រភពចៃដន្យរបស់ host នៅពេលចាប់ផ្ដើម៖

```moonbit
// ចាក់បញ្ចូលកម្មវិធីបង្កើតបៃទំនើងកម្រិតស្ក្រីបដែលផ្គត់ផ្គង់ដោយមេប្រព័ន្ធ
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## ការពិពណ៌នាអ៊ីនទ្រែហ្វេស

### អាល់ហ្គរីទមសេចក្តីសង្ខេប និងការផ្ទៀងផ្ទាត់

- `sha256(data)` / `sha256_hex(data)`៖ គណនាបៃដើម SHA-256 ឬខ្សែអក្សរ Hex
- `sha1(data)` / `sha1_hex(data)`៖ គណនាបៃដើម SHA-1 ឬខ្សែអក្សរ Hex (ដូចជាការផ្ទៀងផ្ទាត់សេចក្តីសង្ខេបស្គ្រីប និងការគណនា handshake)
- `hmac_sha256(key, msg)`៖ គណនាកូដផ្ទៀងផ្ទាត់សារ HMAC-SHA256
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`៖ គណនាគេសបង្កើតពី PBKDF2-HMAC-SHA256
- `md5(data)` / `md5_hex(data)`៖ គណនាសេចក្តីសង្ខេប MD5 សម្រាប់ការផ្ទៀងផ្ទាត់ MD5 បុរាណរបស់ PostgreSQL
- `constant_time_eq(a, b)`៖ ការប្រៀបធៀបស្លាយបៃប្រវែងថេរក្នុងពេលថេរ

### ការអ៊ិនកូដ និងទំនើងសុវត្ថិ

- `hex_encode(data)` / `hex_decode(str)`៖ អ៊ិនកូដ Hex អក្សរតូច និងដេកូដ Hex ASCII ដែលមានប្រវែងគូដោយតឹងរឹង បើទម្រង់មិនត្រឹមត្រូវ ចេញ `CryptoError`
- `base64_encode(data)` / `base64_decode(str)`៖ អ៊ិនកូដ និងដេកូដ Base64 ស្តង់ដារ បើមានកំហុសទម្រង់ ចេញ `CryptoError`
- `base64url_encode(data)` / `base64url_decode(str)`៖ អ៊ិនកូដ និងដេកូដ Base64 ដែលមានសុវត្ថិភាពសម្រាប់ URL ដោយគ្មាន padding (RFC 4648) ពិនិត្យ bit បញ្ចប់ និងចេញ `CryptoError` បើទិន្នន័យបញ្ចូលមិនត្រឹមត្រូវ
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`៖ ទទួលបានបៃទំនើងដែលមានសុវត្ថិភាព ចុះបញ្ជី hook ប្រភពទំនើងផ្ទាល់ខ្លួន និងពិនិត្យថាបរិយាកាសបច្ចុប្បន្នមាន CSPRNG ដែលអាចប្រើបានឬអត់

មើលកូដប្រភព និងការធ្វើតេស្តឯកតានៅ [crypto](https://github.com/anydb-run/api/tree/main/crypto)។
