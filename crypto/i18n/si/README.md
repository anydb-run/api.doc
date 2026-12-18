# crypto

MoonBit මත පමණිවම ක්‍රියාත්මක කළ සංකේතන මූලික ක්‍රියා සහ අහඹු බයිට් විස්තාරණ පුස්තකාලයක්; Native සහ Wasm-GC ඉලක්ක දෙකම සහාය දක්වන අතර, ක්‍රියාකාරී පරිසරයේ අභ්‍යන්තර සංකේතන බන්ඩින් මත රඳා නොපවතී.

SHA-256, SHA-1, HMAC-SHA256, PBKDF2-HMAC-SHA256, MD5 සහ නියත-කාලීන සංසන්දනය ආවරණය කරන අතර, PostgreSQL SCRAM-SHA-256 / MD5 සත්‍යාපනය සහ සාරාංශ කේතන අවශ්‍යතා සපුරාලයි; අහඹු බයිට් Native පැත්තේ ප්‍රතිපාදන සංකේතන අතුරුමුහුණත හරහා පද්ධතියේ එන්ට්‍රොපි මූලාශ්‍රය කියවන අතර, Cloudflare Workers වැනි Wasm-GC පෝෂක පරිසරවලදී හූක් මඟින් පෝෂක අහඹු මූලාශ්‍රය ඇතුළත් කළ හැක.

## භාවිතා නිදර්ශන

`moon.pkg` තුළ ඇතුළත් කරන්න:

```moonbit
import {
  "anydb/api/crypto",
}
```

සන්දේශ සාරාංශ, යතුරු ව්‍යුත්පන්න සහ නියත-කාලීන පරීක්ෂාව සිදු කිරීම:

```moonbit
// SHA-256 සහ HMAC-SHA256 සාරාංශ ගණනය කිරීම
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// SCRAM-SHA-256 නීති අනුව PBKDF2 යතුරු ව්‍යුත්පන්න සිදු කිරීම
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// කාල-පාර්ශ්වික චේනල් වැළැක්වීමට නියත-කාලීන සංසන්දනය භාවිත කිරීම
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

පරිගණක පද්ධතියේ අහඹු උපාංගයක් නොමැති පරිසරවලදී (Cloudflare Workers වැනි), ආරම්භ කිරීමේදී පෝෂක අහඹු මූලාශ්‍රය ලියාපදිංචි කරන්න:

```moonbit
// පෝෂකයෙන් සපයනු ලබන සංකේතන මට්ටමේ අහඹු බයිට් ජනකය ඇතුළත් කිරීම
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## අතුරුමුහුණත් විස්තරය

### සාරාංශ සහ සත්‍යාපන ඇල්ගොරිතම

- `sha256(data)` / `sha256_hex(data)`：SHA-256 මුල් බයිට් හෝ දහසයේ අංක තන්තු ගණනය කිරීම
- `sha1(data)` / `sha1_hex(data)`：SHA-1 මුල් බයිට් හෝ දහසයේ අංක තන්තු ගණනය කිරීම (ස්ක්‍රිප්ට් සාරාංශ පරීක්ෂාව සහ හැන්ඩ්ෂේක් ගණනය වැනි අවස්ථා සඳහා)
- `hmac_sha256(key, msg)`：HMAC-SHA256 සන්දේශ සත්‍යාපන කේතය ගණනය කිරීම
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`：PBKDF2-HMAC-SHA256 ව්‍යුත්පන්න යතුර ගණනය කිරීම
- `md5(data)` / `md5_hex(data)`：MD5 සාරාංශය ගණනය කිරීම; PostgreSQL සාම්ප්‍රදායික MD5 සත්‍යාපනය සඳහා භාවිතා වේ
- `constant_time_eq(a, b)`：නියත දිග බයිට් කැබලි නියත-කාලීනව සංසන්දනය කිරීම

### කේතනය සහ ආරක්ෂිත අහඹුතාව

- `hex_encode(data)` / `hex_decode(str)`：පුංචි අක්ෂර දහසයේ අංක කේතනය සහ නිශ්චිත ඉරට්ටේ දිගක් සහිත ASCII දහසයේ අංක විකේතනය; ආකෘතිය වලංගු නොවන විට `CryptoError` දියත් කෙරේ
- `base64_encode(data)` / `base64_decode(str)`：සම්මත Base64 කේතනය සහ විකේතනය; ආකෘතිය වැරදි විට `CryptoError` දියත් කෙරේ
- `base64url_encode(data)` / `base64url_decode(str)`：පූරණයක් නොමැති URL-ආරක්ෂිත Base64 (RFC 4648) කේතනය සහ විකේතනය; අවසාන බිටු පරීක්ෂා කර වලංගු නොවන ආදානයකදී `CryptoError` දියත් කෙරේ
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`：ආරක්ෂිත අහඹු බයිට් ලබාගැනීම, අභිරුචි අහඹු මූලාශ්‍ර හූක් ලියාපදිංචි කිරීම සහ වත්මන් පරිසරයේ ප්‍රයෝජනවත් CSPRNG එකක් ඇති බව හඳුනා ගැනීම

මූලාශ්‍ර කේතය සහ ඒකක පරීක්ෂණ [crypto](https://github.com/anydb-run/api/tree/main/crypto) හි දැක්වේ.
