So sánh thông lượng đọc-ghi và đóng gói của `@buf.ByteBuf`, `@buf.ReadBuf` và `@buffer.Buffer` trong thư viện chuẩn chính thức của MoonBit (`moonbitlang/core/buffer`) trên Apple M2 Max (ARM64 / macOS) và AMD Ryzen AI Max+ 395 (x86_64 / Linux), với các mục tiêu build Native và Wasm-GC release:

![So sánh thông lượng giữa buf của MoonBit và buffer của thư viện chuẩn](https://x-0.kdns.fr/tn2p0Ne2moRR-vk992AdJAIZx3fncxyhVI8Qd8h1qGM)

- `push_u32_le_4k` và `push_u64_le_4k`: ghi liên tục các số nguyên little-endian, kiểm tra chi phí ghi của chiến lược mở rộng mảng đơn và đóng gói byte nội tuyến
- `push_bytes_64k` và `frame_mux_4k`: bao phủ việc ghi thêm các slice lớn, cũng như đường dẫn tái sử dụng ghép nối tiêu đề, giữ chỗ và điền lại tại chỗ bằng `patch_uint32_le`
- `push_utf8_4k`: kênh nhanh ASCII sao chép trực tiếp theo lô các byte đã mã hóa, tránh quét từng ký tự và mở rộng bộ đệm lặp lại
- `find_byte_4k` và `find_crlf_4k`: `ReadBuf` sử dụng SWAR với mặt nạ byte trong từ để dò tìm song song các ký tự phân tách, giảm bớt các rẽ nhánh theo từng byte
