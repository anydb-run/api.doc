Trên Apple M2 Max (ARM64 / ARMv8 Crypto) và AMD Ryzen AI Max+ 395 (x86_64 / AVX-512 VAES + AES-NI), so sánh thông lượng của `@ihash`, Rust [ihash](https://github.com/u220/ihash) và `@builtin.Hasher` trong thư viện chuẩn MoonBit với các kích thước thông điệp khác nhau và điền luồng khóa CTR:

![So sánh thông lượng giữa MoonBit ihash, Rust ihash và thư viện chuẩn](https://x-0.kdns.fr/I4uIvO08D4440cXCjesy9TgTYmlk9KQHWB1oMiPtF6g)

- Khoảng thông điệp ngắn (từ `hash_16b` đến `hash_256b`): tập trung đo chi phí cố định của quy ước gọi, chuẩn bị khung ngăn xếp và một vòng gấp AES
- Khoảng thông điệp vừa và lớn (từ `hash_1k` đến `hash_1m`): mục tiêu Native tận dụng đường ống chỉ lệnh phần cứng đa kênh để xếp chồng song song các khối đầu vào, khai thác tối đa băng thông truy cập bộ nhớ và giải mã
- `stream_1m`: đánh giá thông lượng đầu ra của `Stream::fill` khi tạo hàng loạt luồng khóa AES-CTR bằng chỉ lệnh phần cứng
- Mục tiêu Wasm-GC chạy triển khai AES T-Table không phân bổ heap, đảm bảo khớp từng bit với triển khai tham chiếu Native và Rust
