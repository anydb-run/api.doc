# crypto

ንጽ በMoonBit ብቻ የተጻፈ የመስህብ ማስገቢያዎችና የዘፈቀደ ባይቶች ማስፋፊያ ላይብረሪ፤ Native እና Wasm-GC ግቦችን በአንድ ጊዜ ይደግፋል፣ በጊዜ ማስኬያ ውስጥ በተዋሃጁ የመስህብ ማስገቢያዎች ላይ ጥገኝነት የለውም።

SHA-256፣ SHA-1፣ HMAC-SHA256፣ PBKDF2-HMAC-SHA256፣ MD5 እና ቋሚ ጊዜ ማነጻጸርን ይሸፍናል፤ የPostgreSQL SCRAM-SHA-256 / MD5 ማረጋገጫንና የዲጀስት ኮዲንግ ፍላጎቶችን ያሟላል፤ የዘፈቀደ ባይቶች በNative ወገን በመድረኩን የመስህብ ገጽታዎች አማካይነት የስርዓት ኢንትሮፒ ምንጭን ይነባሉ፤ በCloudflare Workers እንደሚሉ Wasm-GC አስተናጋጅ አካባቢዎች ደግሞ በሆክ አማካይነት የአስተናጋጁን የዘፈቀደ ምንጭ ማስገባት ይቻላል።

## የአጠቃቀም ምሳሌ

በ`moon.pkg` ውስጥ ያስገቡ፦

```moonbit
import {
  "anydb/api/crypto",
}
```

የመልእክት ዲጀስትን ያሰሉ፣ ቁልፍ ያውጡ እና ቋሚ ጊዜ ማረጋገጫ ያድርጉ፦

```moonbit
// የSHA-256 እና HMAC-SHA256 ዲጀስቶችን ያሰሉ
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// በSCRAM-SHA-256 ደንቦች መሠረት የPBKDF2 ቁልፍ ማውጫን አፈጽሙ
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// የጊዜ ጎን ተዋሳጭን ለመከላከል ቋሚ ጊዜ ማነጻጸርን ይጠቀሙ
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

በኦፕሬቲንግ ሲስተም የዘፈቀደ መሣሪያ የሌለበት አካባቢ (ለምሳሌ Cloudflare Workers) ውስጥ፣ በመነሻ ጊዜ የአስተናጋጁን የዘፈቀደ ምንጭ ዝርዝር ያድርጉ፦

```moonbit
// የአስተናጋጁን የሚሰጥ የመስህብ ደረጃ የዘፈቀደ ባይቶች ማመንጫ ያስገቡ
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## የገጽታዎች መግለጫ

### የዲጀስት እና የማረጋገጫ አልጎሪዝሞች

- `sha256(data)` / `sha256_hex(data)`፦ SHA-256ን የመነሻ ባይቶች ወይም የስድስትና አሥር ሥር ስትሪንግ ያሰሉ
- `sha1(data)` / `sha1_hex(data)`፦ SHA-1ን የመነሻ ባይቶች ወይም የስድስትና አሥር ሥር ስትሪንግ ያሰሉ (ለምሳሌ የስክሪፕት ዲጀስት ማረጋገጫ እና የእጅ ምንጋሪት ስሌት)
- `hmac_sha256(key, msg)`፦ HMAC-SHA256ን የመልእክት ማረጋገጫ ኮድ ያሰሉ
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`፦ PBKDF2-HMAC-SHA256ን የተወጣ ቁልፍ ያሰሉ
- `md5(data)` / `md5_hex(data)`፦ MD5 ዲጀስት ያሰሉ፤ ለPostgreSQL የባህላዊ MD5 ማረጋገጫ ይጠቀማሉ
- `constant_time_eq(a, b)`፦ ቋሚ ርዝመት ያላቸውን የባይቶች ቁርጥራጮች በቋሚ ጊዜ ያነጻጽሩ

### ኮዲንግ እና ደህና የዘፈቀደ ባይቶች

- `hex_encode(data)` / `hex_decode(str)`፦ በትንሹ ፊደላት የተጻፈ የስድስትና አሥር ሥር ኮዲንግ እና ሁለት ለሁለት ርዝመት ያለውን ASCII የስድስትና አሥር ሥር ዲኮዲንግ፤ ቅርጹ ሕገወጥ ከሆነ `CryptoError` ይለቃል
- `base64_encode(data)` / `base64_decode(str)`፦ መደበኛ Base64 ኮዲንግ እና ዲኮዲንግ፤ ቅርጹ ስህተት ከሆነ `CryptoError` ይለቃል
- `base64url_encode(data)` / `base64url_decode(str)`፦ ማሟያ የሌለው ለURL ደህና የሆነ Base64 (RFC 4648) ኮዲንግ እና ዲኮዲንግ፤ የመጨረሻ ቢቶችን ይፈትሻል እና ሕገወጥ ግብዓት ሲኖር `CryptoError` ይለቃል
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`፦ ደህና የዘፈቀደ ባይቶችን ያግኙ፣ የራስዎን የዘፈቀደ ምንጭ ሆክ ዝርዝር ያድርጉ እና በአሁኑ አካባቢ ጥቅም ላይ ሊውል የሚችል CSPRNG እንዳለ ለይተው ይወስኑ

የምንጭ ኮዱ እና የሙከራ ፈተናዎች [crypto](https://github.com/anydb-run/api/tree/main/crypto) ውስጥ አሉ።
