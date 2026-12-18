# crypto

MoonBit’da to‘liq amalga oshirilgan shifrlash primitivlari va tasodifiy baytlar kengaytma kutubxonasi; Native va Wasm-GC maqsadlarini birdek qo‘llab-quvvatlaydi, ish vaqti ichida o‘rnatilgan kriptografiya bog‘lanishlariga bog‘liqlik talab etilmaydi.

SHA-256, SHA-1, HMAC-SHA256, PBKDF2-HMAC-SHA256, MD5 hamda doimiy vaqtli taqqoslashni qamrab oladi; PostgreSQL SCRAM-SHA-256 / MD5 autentifikatsiyasi va xulosa kodlash ehtiyojlarini qondiradi. Tasodifiy baytlar Native tomonida platformaning kriptografik interfeysi orqali tizim entropiya manbasidan o‘qiladi, Cloudflare Workers kabi Wasm-GC host muhitlarida esa hook yordamida host tasodifiylik manbasi kiritilishi mumkin.

## Foydalanish misoli

`moon.pkg` fayliga kiritish:

```moonbit
import {
  "anydb/api/crypto",
}
```

Xabar xulosasini hisoblash, kalitni keltirib chiqarish va doimiy vaqtli tekshiruvni bajarish:

```moonbit
// SHA-256 va HMAC-SHA256 xulosalarini hisoblash
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// SCRAM-SHA-256 qoidalariga muvofiq PBKDF2 kalitini keltirib chiqarish
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// Vaqtga bog‘liq yon kanal hujumlarining oldini olish uchun doimiy vaqtli taqqoslashdan foydalanish
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

Operatsion tizimning tasodifiylik qurilmalari mavjud bo‘lmagan muhitlarda (masalan, Cloudflare Workers) ishga tushishda host tasodifiylik manbasini ro‘yxatdan o‘tkazish:

```moonbit
// Host tomonidan taqdim etilgan kriptografik darajadagi tasodifiy baytlar generatorini kiritish
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## Interfeyslar tavsifi

### Xulosa va autentifikatsiya algoritmlari

- `sha256(data)` / `sha256_hex(data)`: SHA-256 ning asl baytlari yoki o‘n oltilik ketma-ketligini hisoblash
- `sha1(data)` / `sha1_hex(data)`: SHA-1 ning asl baytlari yoki o‘n oltilik ketma-ketligini hisoblash (masalan, skript xulosasini tekshirish va qo‘l siquvini hisoblash)
- `hmac_sha256(key, msg)`: HMAC-SHA256 xabarni autentifikatsiya qilish kodini hisoblash
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`: PBKDF2-HMAC-SHA256 orqali keltirib chiqarilgan kalitni hisoblash
- `md5(data)` / `md5_hex(data)`: PostgreSQL’ning an’anaviy MD5 autentifikatsiyasi uchun MD5 xulosasini hisoblash
- `constant_time_eq(a, b)`: Bir xil uzunlikdagi bayt kesimlarini doimiy vaqtli taqqoslash

### Kodlash va xavfsiz tasodifiylik

- `hex_encode(data)` / `hex_decode(str)`: Kichik harfli o‘n oltilik kodlash va aniq juft uzunlikdagi ASCII o‘n oltilik ketma-ketligini dekodlash; format nojo‘ya bo‘lsa, `CryptoError` tashlanadi
- `base64_encode(data)` / `base64_decode(str)`: Standart Base64 kodlash va dekodlash; format xato bo‘lsa, `CryptoError` tashlanadi
- `base64url_encode(data)` / `base64url_decode(str)`: Qo‘shimcha belgilarisiz URL-ga xavfsiz Base64 (RFC 4648) kodlash va dekodlash; oxirgi bitlarni tekshiradi va nojo‘ya kirishda `CryptoError` tashlanadi
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`: Xavfsiz tasodifiy baytlarni olish, maxsus tasodifiylik manbasi hook’ini ro‘yxatdan o‘tkazish va joriy muhitda mavjud CSPRNG bor-yo‘qligini aniqlash

Manba kodi va birlik sinovlari [crypto](https://github.com/anydb-run/api/tree/main/crypto) da joylashgan.
