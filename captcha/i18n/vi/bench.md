So sánh thông lượng tạo, kết xuất và xác minh của `@captcha` (Native C/SIMD và Wasm-GC) cùng Rust [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify) trên nền tảng Apple M2 Max (ARM64) và AMD Ryzen AI Max+ 395 (x86_64), ở kích thước canvas mặc định:

![So sánh thông lượng giữa MoonBit captcha và Rust captcha_verify](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- Quy trình tạo hoàn chỉnh thống kê riêng thời gian kết xuất hạt và mã hóa WebP động; backend Native bật pha hạt dạng mảng struct, vẽ ánh sáng môi trường bằng NEON / AVX2 và khử răng cưa vệt sáng không rẽ nhánh
- Việc suy luận tọa độ gợi ý (`targets`) và xác minh nhấp chuột (`verify`) chỉ liên quan đến tính toán trạng thái BLAKE3 và WyRand, không cần mã hóa hay giải mã bộ đệm pixel
- Wasm-GC và Native tạo ra vị trí trúng khớp nhau theo từng tọa độ khi cùng cấu hình, cùng giá trị muối và cùng hạt giống
