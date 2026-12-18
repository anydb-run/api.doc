# crypto

Tamamilə MoonBit-də həyata keçirilmiş şifrələmə primitivləri və təsadüfi baytlar genişləndirmə kitabxanası, həm Native, həm də Wasm-GC hədəflərini dəstəkləyir, zaman üçün daxili kriptografiya bağlamalarından asılı deyil.

SHA-256, SHA-1, HMAC-SHA256, PBKDF2-HMAC-SHA256, MD5 və sabit zamanlı müqayisəni əhatə edir, PostgreSQL SCRAM-SHA-256 / MD5 autentifikasiyası və xülasə kodlaşdırma tələblərini qarşılayır; təsadüfi baytlar Native tərəfdə platforma kriptografiya interfeysləri vasitəsilə sistem entropiya mənbələrindən oxunur, Cloudflare Workers kimi Wasm-GC ev sahibi mühitlərində isə qarmaq vasitəsilə ev sahibi təsadüfi mənbənin daxil edilməsi mümkündür.

## İstifadə nümunələri

`moon.pkg` faylında daxil edin:

```moonbit
import {
  "anydb/api/crypto",
}
```

Mesaj xülasəsini hesablayın, açar törədin və sabit zamanlı yoxlama aparın:

```moonbit
// SHA-256 və HMAC-SHA256 xülasələrini hesablayın
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// SCRAM-SHA-256 qaydalarına uyğun PBKDF2 açar törətməsi həyata keçirin
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// Zaman kanal hücumlarından qaçmaq üçün sabit zamanlı müqayisədən istifadə edin
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

Əməliyyat sisteminin təsadüfi cihazı olmayan mühitlərdə (məsələn, Cloudflare Workers) başlanğıcda ev sahibi təsadüfi mənbəni qeydiyyata alın:

```moonbit
// Ev sahibi tərəfindən təmin edilən kriptografiya səviyyəli təsadüfi bayt generatorunu daxil edin
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## İnterfeys izahı

### Xülasə və autentifikasiya alqoritmləri

- `sha256(data)` / `sha256_hex(data)`: SHA-256 ilkin baytlarını və ya altılıq-16 simvol strukturlarını hesablayır
- `sha1(data)` / `sha1_hex(data)`: SHA-1 ilkin baytlarını və ya altılıq-16 simvol strukturlarını hesablayır (məsələn, skript xülasəsinin yoxlanması və əl sıxışma hesablanması)
- `hmac_sha256(key, msg)`: HMAC-SHA256 mesaj autentifikasiya kodunu hesablayır
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`: PBKDF2-HMAC-SHA256 törədilmiş açarını hesablayır
- `md5(data)` / `md5_hex(data)`: PostgreSQL ənənəvi MD5 autentifikasiyası üçün MD5 xülasəsini hesablayır
- `constant_time_eq(a, b)`: Sabit uzunluqlu bayt dilimlərinin sabit zamanlı müqayisəsi

### Kodlaşdırma və təhlükəsiz təsadüflük

- `hex_encode(data)` / `hex_decode(str)`: Kiçik hərflərlə altılıq-16 kodlaşdırma və cüt uzunluqlu ASCII altılıq-16 strukturlarının ciddi dekodlanması; format qeyri-düzgün olduqda `CryptoError` atılır
- `base64_encode(data)` / `base64_decode(str)`：Standart Base64 kodlaşdırma və kodun açılması; format səhvində `CryptoError` atılır
- `base64url_encode(data)` / `base64url_decode(str)`：Doldurulmamış URL-ə təhlükəsiz Base64（RFC 4648）kodlaşdırma və kodun açılması; son bitlər yoxlanılır və qeyri-düzgün girişdə `CryptoError` atılır
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`：Təhlükəsiz təsadüfi baytları əldə etmək, fərdi təsadüfi mənbə hookunu qeydiyyatdan keçirmək və cari mühitdə işlək CSPRNG-ə malik olub-olmadığını yoxlamaq

Mənbə kodu və vahid testlər üçün [crypto](https://github.com/anydb-run/api/tree/main/crypto) baxın.
