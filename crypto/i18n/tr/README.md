# crypto

Tamamen MoonBit ile uygulanmış kriptografik ilkel ve rastgele bayt genişletme kütüphanesi; hem Native hem de Wasm-GC hedeflerini destekler, çalışma zamanı yerleşik kriptografi bağlamalarına bağımlılık gerektirmez。

SHA-256, SHA-1, HMAC-SHA256, PBKDF2-HMAC-SHA256, MD5 ve sabit zamanlı karşılaştırma kapsar; PostgreSQL SCRAM-SHA-256 / MD5 kimlik doğrulaması ile özet kodlama gereksinimlerini karşılar; rastgele baytlar Native tarafında platform kriptografi arayüzü üzerinden sistem entropi kaynağından okunur, Cloudflare Workers gibi Wasm-GC barındırma ortamlarında ise kancalar aracılığıyla barındırıcı rastgelelik kaynağı enjekte edilebilir。

## Kullanım örnekleri

`moon.pkg` dosyasına dahil edin：

```moonbit
import {
  "anydb/api/crypto",
}
```

Mesaj özetini hesaplayın, anahtar türetmesi yapın ve sabit zamanlı doğrulama gerçekleştirin：

```moonbit
// SHA-256 ve HMAC-SHA256 özetlerini hesaplayın
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// SCRAM-SHA-256 kurallarına göre PBKDF2 anahtar türetmesi gerçekleştirin
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// Zamanlama yan kanallarını önlemek için sabit zamanlı karşılaştırma kullanın
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

İşletim sistemi rastgelelik aygıtı bulunmayan ortamlarda (Cloudflare Workers gibi), başlangıçta barındırıcı rastgelelik kaynağını kaydedin：

```moonbit
// Barındırıcı tarafından sağlanan kriptografik düzeyde rastgele bayt oluşturucuyu enjekte edin
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## Arayüz açıklaması

### Özet ve kimlik doğrulama algoritmaları

- `sha256(data)` / `sha256_hex(data)`：SHA-256 ham bayt veya onaltılık dize özetini hesaplar
- `sha1(data)` / `sha1_hex(data)`：SHA-1 ham bayt veya onaltılık dize özetini hesaplar (betik özet doğrulaması ve el sıkışma hesaplamaları gibi)
- `hmac_sha256(key, msg)`：HMAC-SHA256 mesaj kimlik doğrulama kodunu hesaplar
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`：PBKDF2-HMAC-SHA256 türetilmiş anahtarını hesaplar
- `md5(data)` / `md5_hex(data)`：PostgreSQL geleneksel MD5 kimlik doğrulaması için MD5 özetini hesaplar
- `constant_time_eq(a, b)`：Sabit uzunluktaki bayt dilimlerini sabit zamanda karşılaştırır

### Kodlama ve güvenli rastgelelik

- `hex_encode(data)` / `hex_decode(str)`：Küçük harfli onaltılık kodlama ve yalnızca çift uzunluklu ASCII onaltılık diziler için ayrıştırma; geçersiz biçimde `CryptoError` fırlatır
- `base64_encode(data)` / `base64_decode(str)`：Standart Base64 kodlama ve ayrıştırma; geçersiz biçimde `CryptoError` fırlatır
- `base64url_encode(data)` / `base64url_decode(str)`：Dolgusuz URL güvenli Base64 (RFC 4648) kodlama ve ayrıştırma; son bitleri doğrular ve geçersiz girdide `CryptoError` fırlatır
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`：Güvenli rastgele baytlar elde etme, özel rastgelelik kaynağı kancası kaydetme ve mevcut ortamda kullanılabilir bir CSPRNG olup olmadığını denetleme

Kaynak kodu ve birim testleri için [crypto](https://github.com/anydb-run/api/tree/main/crypto) dizinine bakın。
