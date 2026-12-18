Dựa trên Apple M2 Max (ARM64 / ARMv8 NEON) và AMD Ryzen AI Max+ 395 (x86_64 / AVX-512F+BW + AVX2), so sánh thông lượng của `@blake3` với `blake3` chính thức của Rust và [b3_tree](https://github.com/u220/b3_tree) trong các trường hợp đầu vào liên tục, cây con phân khối (`hash_blocks`) và hợp nhất nút cha (`merge_root`):

![So sánh thông lượng giữa MoonBit blake3, Rust blake3 và b3_tree](https://x-0.kdns.fr/ilJj_1HjSSNLbRQfhG_t2M7qvvQVeTb41cpkQTyBi6Q)

- Tin nhắn ngắn (từ `hash_64b` đến `hash_1k`): đường dẫn thanh ghi vô hướng một khối nén trực tiếp, tránh độ trễ điều phối và nạp SIMD
- Nhiều khối và tin nhắn lớn (từ `hash_16k` đến `hash_4m`): mục tiêu Native phân phối tại thời điểm chạy theo đặc tính bộ xử lý, kích hoạt nhân nén song song nhiều khối ARMv8 NEON hoặc x86 AVX2 / AVX-512
- `hash_blocks_4m` và `merge_root`: đánh giá thông lượng khi phân chia cây con Merkle theo kích thước cố định và hợp nhất tăng dần tóm tắt gốc, đầu ra đảm bảo nhất quán byte với đặc tả của `b3_tree`
- Mục tiêu Wasm-GC chạy đường dẫn thanh ghi vô hướng, cân bằng giữa khả năng di chuyển đa nền tảng và tính nhất quán đầu ra
