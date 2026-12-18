# crypto

ପୂର୍ଣ୍ଣାଙ୍ଗ MoonBitରେ କାର୍ଯ୍ୟାନ୍ୱିତ ଏନ୍‌କ୍ରିପ୍ସନ୍ ପ୍ରାଇମିଟିଭ୍ ଓ ଯାଦୃଚ୍ଛିକ ବାଇଟ୍ ସମ୍ପ୍ରସାରଣ ଲାଇବ୍ରେରି, ଯାହା Native ଓ Wasm-GC ଉଭୟ ଲକ୍ଷ୍ୟକୁ ସମର୍ଥନ କରେ ଏବଂ ରନ୍‌ଟାଇମ୍‌ର ଅନ୍ତର୍ନିହିତ କ୍ରିପ୍ଟୋଗ୍ରାଫି ବାଇଣ୍ଡିଂ ଉପରେ ନିର୍ଭର କରେ ନାହିଁ।

SHA-256, SHA-1, HMAC-SHA256, PBKDF2-HMAC-SHA256, MD5 ଏବଂ ସ୍ଥିର-ସମୟ ତୁଳନାକୁ ଅନ୍ତର୍ଭୁକ୍ତ କରେ, ଯାହା PostgreSQL SCRAM-SHA-256 / MD5 ପ୍ରମାଣୀକରଣ ଓ ଡାଇଜେଷ୍ଟ ଏନ୍‌କୋଡିଂ ଆବଶ୍ୟକତା ପୂରଣ କରେ; Native ପକ୍ଷରେ ଯାଦୃଚ୍ଛିକ ବାଇଟ୍ ପାଇଁ ପ୍ଲାଟଫର୍ମ କ୍ରିପ୍ଟୋଗ୍ରାଫି ଇଣ୍ଟରଫେସ୍ ମାଧ୍ୟମରେ ସିଷ୍ଟମ୍ ଏଣ୍ଟ୍ରୋପି ଉତ୍ସ ପଢ଼ାଯାଏ, ଏବଂ Cloudflare Workers ପରି Wasm-GC ହୋଷ୍ଟ ପରିବେଶରେ ହୁକ୍ ମାଧ୍ୟମରେ ହୋଷ୍ଟର ଯାଦୃଚ୍ଛିକ ଉତ୍ସ ସନ୍ନିବେଶ କରାଯାଇପାରେ।

## ବ୍ୟବହାର ଉଦାହରଣ

`moon.pkg`ରେ ଆମଦାନି କରନ୍ତୁ:

```moonbit
import {
  "anydb/api/crypto",
}
```

ସନ୍ଦେଶ ଡାଇଜେଷ୍ଟ ଗଣନା, କୀ ନିଷ୍ପତ୍ତି ଏବଂ ସ୍ଥିର-ସମୟ ଯାଞ୍ଚ:

```moonbit
// SHA-256 ଓ HMAC-SHA256 ଡାଇଜେଷ୍ଟ ଗଣନା କରନ୍ତୁ
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// SCRAM-SHA-256 ନିୟମ ଅନୁସାରେ PBKDF2 କୀ ନିଷ୍ପତ୍ତି କରନ୍ତୁ
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// ସମୟ-ଆଧାରିତ ସାଇଡ୍-ଚ୍ୟାନେଲ୍ ରୋକିବା ପାଇଁ ସ୍ଥିର-ସମୟ ତୁଳନା ବ୍ୟବହାର କରନ୍ତୁ
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

ଅପରେଟିଂ ସିଷ୍ଟମ୍‌ର ଯାଦୃଚ୍ଛିକ ଡିଭାଇସ୍ ନଥିବା ପରିବେଶରେ (ଯେପରି Cloudflare Workers), ଆରମ୍ଭ ସମୟରେ ହୋଷ୍ଟର ଯାଦୃଚ୍ଛିକ ଉତ୍ସ ପଞ୍ଜୀକରଣ କରନ୍ତୁ:

```moonbit
// ହୋଷ୍ଟ ଦ୍ୱାରା ଯୋଗାଇଥିବା କ୍ରିପ୍ଟୋଗ୍ରାଫିକ୍-ସ୍ତରୀୟ ଯାଦୃଚ୍ଛିକ ବାଇଟ୍ ଜେନେରେଟର୍ ସନ୍ନିବେଶ କରନ୍ତୁ
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## ଇଣ୍ଟରଫେସ୍ ବିବରଣୀ

### ଡାଇଜେଷ୍ଟ ଓ ପ୍ରମାଣୀକରଣ ଆଲଗୋରିଦମ୍

- `sha256(data)` / `sha256_hex(data)`: SHA-256ର ମୂଳ ବାଇଟ୍ କିମ୍ବା ହେକ୍ସାଡେସିମାଲ୍ ଷ୍ଟ୍ରିଂ ଗଣନା କରେ
- `sha1(data)` / `sha1_hex(data)`: SHA-1ର ମୂଳ ବାଇଟ୍ କିମ୍ବା ହେକ୍ସାଡେସିମାଲ୍ ଷ୍ଟ୍ରିଂ ଗଣନା କରେ (ଯେପରି ସ୍କ୍ରିପ୍ଟ ଡାଇଜେଷ୍ଟ ଯାଞ୍ଚ ଓ ହ୍ୟାଣ୍ଡଶେକ୍ ଗଣନା)
- `hmac_sha256(key, msg)`: HMAC-SHA256 ସନ୍ଦେଶ ପ୍ରମାଣୀକରଣ କୋଡ୍ ଗଣନା କରେ
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`: PBKDF2-HMAC-SHA256 ନିଷ୍ପନ୍ନ କୀ ଗଣନା କରେ
- `md5(data)` / `md5_hex(data)`: MD5 ଡାଇଜେଷ୍ଟ ଗଣନା କରେ, ଯାହା PostgreSQLର ପାରମ୍ପରିକ MD5 ପ୍ରମାଣୀକରଣ ପାଇଁ ବ୍ୟବହୃତ ହୁଏ
- `constant_time_eq(a, b)`: ସ୍ଥିର-ଦୈର୍ଘ୍ୟ ବାଇଟ୍ ସ୍ଲାଇସ୍‌ଗୁଡ଼ିକର ସ୍ଥିର-ସମୟ ତୁଳନା

### ଏନ୍‌କୋଡିଂ ଓ ସୁରକ୍ଷିତ ଯାଦୃଚ୍ଛିକତା

- `hex_encode(data)` / `hex_decode(str)`: ଛୋଟ-ଅକ୍ଷର ହେକ୍ସାଡେସିମାଲ୍ ଏନ୍‌କୋଡିଂ ଏବଂ କଠୋର ଯୁଗ୍ମ-ଦୈର୍ଘ୍ୟ ASCII ହେକ୍ସାଡେସିମାଲ୍ ଡିକୋଡିଂ; ଅବୈଧ ଫର୍ମାଟ୍ ହେଲେ `CryptoError` ଉତ୍ପନ୍ନ କରେ
- `base64_encode(data)` / `base64_decode(str)`: ମାନକ Base64 ଏନ୍‌କୋଡିଂ ଓ ଡିକୋଡିଂ; ଫର୍ମାଟ୍ ତ୍ରୁଟି ହେଲେ `CryptoError` ଉତ୍ପନ୍ନ କରେ
- `base64url_encode(data)` / `base64url_decode(str)`: ପ୍ୟାଡିଂ-ବିହୀନ URL-ସୁରକ୍ଷିତ Base64 (RFC 4648) ଏନ୍‌କୋଡିଂ ଓ ଡିକୋଡିଂ; ଶେଷ ବିଟ୍‌ଗୁଡ଼ିକ ଯାଞ୍ଚ କରେ ଏବଂ ଅବୈଧ ଇନ୍‌ପୁଟ୍ ହେଲେ `CryptoError` ଉତ୍ପନ୍ନ କରେ
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`: ସୁରକ୍ଷିତ ଯାଦୃଚ୍ଛିକ ବାଇଟ୍ ପ୍ରାପ୍ତ କରେ, କସ୍ଟମ୍ ଯାଦୃଚ୍ଛିକ ଉତ୍ସ ହୁକ୍ ପଞ୍ଜୀକରଣ କରେ ଏବଂ ବର୍ତ୍ତମାନ ପରିବେଶରେ ଉପଲବ୍ଧ CSPRNG ଅଛି କି ନାହିଁ ଯାଞ୍ଚ କରେ

ସୋର୍ସ କୋଡ୍ ଓ ୟୁନିଟ୍ ଟେଷ୍ଟଗୁଡ଼ିକ [crypto](https://github.com/anydb-run/api/tree/main/crypto)ରେ ଉପଲବ୍ଧ।
