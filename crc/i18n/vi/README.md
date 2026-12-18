# crc

Thư viện kiểm tra dư thừa vòng lặp (CRC) được triển khai hoàn toàn bằng MoonBit, đồng thời hỗ trợ các mục tiêu Native, Wasm-GC, Wasm và JS.

Tích hợp sẵn CRC16-XMODEM, CRC16-CCITT-FALSE, cùng CRC32 và CRC32C được tối ưu hóa bằng bảng tra cứu song song, đồng thời cung cấp bộ tính toán luồng tăng dần và giao diện hợp nhất ma trận GF(2).

## Ví dụ sử dụng

Đưa vào trong `moon.pkg`:

```moonbit
import {
  "anydb/api/crc",
}
```

Tính toán một lần hoặc tính toán tăng dần theo từng khối rồi hợp nhất checksum:

```moonbit
// Tính toán một lần CRC16-XMODEM, CRC32 và CRC32C
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// Tái sử dụng sau khi đặt lại bộ tính toán tăng dần theo từng khối
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// Hợp nhất checksum của hai đoạn dữ liệu mà không cần dữ liệu gốc
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## Thuật toán và tính năng

- Tất cả giao diện đều chấp nhận `BytesView`, đọc theo phân mảnh mà không cần sao chép
- CRC32 và CRC32C sử dụng vòng lặp chính dựa trên bảng tra cứu theo lát cắt, mỗi lần lặp xử lý đồng thời nhiều byte để tăng thông lượng cho dữ liệu lớn
- `crc32_combine` và `crc32c_combine` dựa trên lũy thừa nhanh ma trận GF(2), hợp nhất checksum theo phân đoạn trong thời gian logarit

## Giải thích giao diện

### Kiểm tra 16 bit

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)`: Tính toán một lần CRC16-XMODEM cho lát cắt byte hoặc chuỗi ASCII thuần túy (giá trị ban đầu là toàn 0, phù hợp cho băm khe cụm)
- `crc16_ccitt(data)`: Tính toán một lần CRC16-CCITT-FALSE
- `Crc16::xmodem()` / `Crc16::ccitt()`: Tạo bộ tính toán tăng dần, sử dụng cùng với `update(chunk)`, `finalize()`, `reset()`

### Kiểm tra 32 bit

- `crc32(data)` / `crc32c(data)`: Tính toán một lần checksum IEEE 802.3 và Castagnoli
- `Crc32::ieee()` / `Crc32::castagnoli()`: Tạo bộ tính toán tăng dần, sử dụng cùng với `update(chunk)`, `finalize()`, `reset()`
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)`: Hợp nhất checksum của hai đoạn liền kề thành checksum của dữ liệu được nối lại

Mã nguồn và bài kiểm tra xem tại [crc](https://github.com/anydb-run/api/tree/main/crc).
