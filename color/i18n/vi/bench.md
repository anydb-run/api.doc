Dựa trên Apple M2 Max (ARM64 / ARMv8 NEON) và AMD Ryzen AI Max+ 395 (x86_64 / AVX2 + AVX-512), so sánh thông lượng của `@color` và C `libwebp` trong việc chuyển đổi qua lại giữa RGB8 / RGBA8 với YUV420 ở độ phân giải SD và HD, cùng lấy mẫu tăng độ phân giải màu kép tuyến tính:

![So sánh thông lượng giữa MoonBit color và C libwebp](https://x-0.kdns.fr/C29Yv7WbbD5CjFrMyPGA8-MpBhhUuiyPuVMzXgIcGxQ)

- Chuyển đổi xuôi (`rgb_to_yuv_512` và `rgba_to_yuv_1080p`): sử dụng tải vector theo nhóm nhiều pixel và phép nhân-gộp ma trận số nguyên cố định, backend Native hợp nhất việc lấy mẫu giảm độ phân giải màu trên NEON và AVX2
- Lấy mẫu tăng độ phân giải kép tuyến tính ngược (`yuv_to_rgb_512` và `yuv_to_rgba_1080p`): so sánh với đường dẫn tham khảo `WebPPictureYUVAToARGB` trong `libwebp`, duy trì tính nhất quán bit đầu ra BT.601
- Mục tiêu Wasm-GC thay thế phép nhân và cắt theo từng pixel bằng bảng tra cứu LUT không rẽ nhánh và mở rộng theo dòng quét, vừa đảm bảo tính xác định đa nền tảng vừa tối ưu tốc độ thực thi
