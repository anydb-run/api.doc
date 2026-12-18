# crypto

Thư viện mở rộng nguyên ngữ mã hóa và byte ngẫu nhiên được triển khai hoàn toàn bằng MoonBit, hỗ trợ cả mục tiêu Native lẫn Wasm-GC, không cần phụ thuộc vào các liên kết mật mã tích hợp sẵn của runtime.

Phủ sóng SHA-256, SHA-1, HMAC-SHA256, PBKDF2-HMAC-SHA256, MD5 và so sánh thời gian hằng, đáp ứng yêu cầu xác thực PostgreSQL SCRAM-SHA-256 / MD5 cũng như mã hóa tóm tắt; byte ngẫu nhiên trên nền Native đọc nguồn entropy hệ thống qua giao diện mật mã của nền tảng, còn trong môi trường máy chủ Wasm-GC như Cloudflare Workers có thể tiêm nguồn ngẫu nhiên từ host qua hook.

## Ví dụ sử dụng

Nhập vào trong `moon.pkg`:

```moonbit
import {
  "anydb/api/crypto",
}
```

Tính toán tóm tắt thông điệp, dẫn xuất khóa và thực hiện so sánh thời gian hằng:

```moonbit
// Tính toán tóm tắt SHA-256 và HMAC-SHA256
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// Thực hiện dẫn xuất khóa PBKDF2 theo quy tắc SCRAM-SHA-256
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// Dùng so sánh thời gian hằng để tránh kênh phụ thuộc thời gian
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

Trong môi trường không có thiết bị ngẫu nhiên của hệ điều hành (như Cloudflare Workers), đăng ký nguồn ngẫu nhiên từ host khi khởi động:

```moonbit
// Tiêm trình tạo byte ngẫu nhiên cấp mật mã do host cung cấp
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## Giải thích giao diện

### Thuật toán tóm tắt và xác thực

- `sha256(data)` / `sha256_hex(data)`: tính toán SHA-256 dưới dạng byte thô hoặc chuỗi thập lục phân
- `sha1(data)` / `sha1_hex(data)`: tính toán SHA-1 dưới dạng byte thô hoặc chuỗi thập lục phân (như xác minh tóm tắt tập lệnh và tính toán bắt tay)
- `hmac_sha256(key, msg)`: tính toán mã xác thực thông điệp HMAC-SHA256
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`: tính toán khóa dẫn xuất PBKDF2-HMAC-SHA256
- `md5(data)` / `md5_hex(data)`: tính toán tóm tắt MD5, dùng cho xác thực MD5 truyền thống của PostgreSQL
- `constant_time_eq(a, b)`: so sánh lát cắt byte định dài theo thời gian hằng

### Mã hóa và ngẫu nhiên an toàn

- `hex_encode(data)` / `hex_decode(str)`: mã hóa thập lục phân chữ thường và giải mã chuỗi thập lục phân ASCII có độ dài chẵn nghiêm ngặt, ném ra `CryptoError` khi định dạng không hợp lệ
- `base64_encode(data)` / `base64_decode(str)`: mã hóa và giải mã Base64 tiêu chuẩn, ném ra `CryptoError` khi định dạng sai
- `base64url_encode(data)` / `base64url_decode(str)`: mã hóa và giải mã Base64 an toàn cho URL không có phần đệm (RFC 4648), kiểm tra bit cuối và ném ra `CryptoError` khi đầu vào không hợp lệ
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`: lấy byte ngẫu nhiên an toàn, đăng ký hook nguồn ngẫu nhiên tùy chỉnh và kiểm tra xem môi trường hiện tại có CSPRNG khả dụng hay không

Mã nguồn và bài kiểm tra đơn vị xem tại [crypto](https://github.com/anydb-run/api/tree/main/crypto).
