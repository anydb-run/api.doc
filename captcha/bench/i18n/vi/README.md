# captcha/bench

Bộ công cụ đo hiệu năng đầu cuối cho tạo mã xác nhấp chọn hạt ánh sáng, kết xuất hạt, mã hóa hoạt ảnh WebP và xác minh nhấp chuột.

Thư viện cốt lõi nằm tại [captcha](https://github.com/anydb-run/api/tree/main/captcha), chỉ số so sánh xem trong phần đánh giá hiệu năng của tài liệu thư viện cốt lõi.

## Cách chạy

Chạy bài kiểm tra hiệu năng đầu cuối Native và Wasm-GC:

```bash
./native.release.js captcha/bench
./wasm.gc.release.js captcha/bench
```

Chạy bài kiểm tra so sánh đầu cuối MoonBit và Rust rồi tạo kết quả:

```bash
bun ./captcha/bench/script/run.js
```

Sử dụng công cụ lấy mẫu và dịch ngược để phân tích các hàm nóng:

```bash
./tool/prof.js captcha/bench
./tool/wat.js captcha/bench
```

## Hạng mục đánh giá

- Tạo thử thách hoàn chỉnh: tổng thời gian bao gồm lập kế hoạch bố cục, nội suy ánh sáng môi trường, kết xuất hạt và mã hóa hoạt ảnh WebP
- Chỉ kết xuất hạt: thống kê riêng thời gian bố cục `targets` và tổng hợp hạt cùng nền ở mỗi khung hình
- Chỉ suy luận mục tiêu: đánh giá thời gian suy ra tọa độ thuần bằng BLAKE3 và WyRand
- Xác minh nhấp chuột: đánh giá thời gian tiêu thụ lưu trữ và kiểm tra khớp vùng tròn
