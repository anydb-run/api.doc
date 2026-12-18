# anydb/icode

Thư viện chuỗi hóa và giải chuỗi nhị phân theo cột của MoonBit, nhắm đến cả hai mục tiêu Native (LLVM) và Wasm-GC, duy trì tương thích từng byte qua giao thức wire little-endian với `icode` (Rust) và `@i18n.site/icode` (JS)。

Các trường cùng kiểu được tổ chức lại theo cột, kết hợp nén bit, vá ngoại lệ PFOR, từ điển chuỗi phân đoạn và kênh v128 SIMD / scalar, cân bằng giữa thông lượng cao và kích thước mã hóa thấp。

## Cài đặt và cấu hình

Thêm phụ thuộc runtime vào dự án và cài đặt công cụ dòng lệnh sinh mã：

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Trong thư mục gói cần mã hóa/giải mã, hãy cấu hình `moon.pkg` (sử dụng không gian tên thuộc tính công cụ bên ngoài của MoonBit `#icode.*`, trình biên dịch không phát ra cảnh báo nào, không cần tắt bất kỳ cảnh báo nào):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## Bắt đầu nhanh

Gắn chú thích `#icode._` lên struct hoặc enum (hoặc gắn riêng `#icode.encode` / `#icode.decode`):

```moonbit
#icode._
pub enum Kind {
  Sensor
  Gateway
}

#icode._
pub struct Metric {
  id : UInt
  kind : Kind
  label : String
  value : Float
}
```

Chạy `icode-gen` để sinh mã mã hóa/giải mã `*.icode.mbt` trong cùng thư mục (chế độ xác thực CI dùng `icode-gen --check`)：

```bash
icode-gen
icode-gen --check
```

Nối chuỗi hoặc giải chuỗi trực tiếp trong mã nghiệp vụ：

```moonbit
// Mã hóa và giải mã trực tiếp
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// Tái sử dụng bộ đệm đầu ra để giảm cấp phát bộ nhớ
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Giới hạn chiều dài giải mã tùy chỉnh (chống đầu vào sai định dạng ác ý)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## Thành phần module

- `anydb/icode/lib`: Runtime nhị phân theo cột cốt lõi (`Encode`, `Decode`, `Out`, `IcodeError`, bộ giải mã nén SIMD và scalar)
- `anydb/icode/ast`: thư viện phân tích cú pháp và bộ tạo mã cho `#icode.*` dựa trên `moonbitlang/parser`
- `anydb/icode/icode-gen`: Công cụ sinh mã dạng thực thi độc lập `icode-gen`, quét mã nguồn và sinh `*.icode.mbt`

## Đánh giá hiệu năng

Dựa trên bốn bộ benchmark `log`, `mesh`, `minecraft_savedata`, `mk48`, so sánh `moonbitlang/protobuf` và `@json` chính thức dưới môi trường Native (Apple M2 Max) và Wasm-GC (moonrun release)：

- So với `moonbitlang/protobuf`: thông lượng trung bình hình học của tuần tự hóa trên hai mục tiêu tăng 16,5x (Native 31,0x, Wasm-GC 8,8x), giải tuần tự hóa tăng 10,8x (Native 8,9x, Wasm-GC 13,0x), kích thước gốc giảm 57,5%
- So với `core/json`: thông lượng trung bình hình học của tuần tự hóa trên hai mục tiêu tăng 23,6x (Native 33,1x, Wasm-GC 16,8x), giải tuần tự hóa tăng 28,8x (Native 26,7x, Wasm-GC 31,1x), kích thước gốc giảm 87,6%

![So sánh thông lượng tuần tự hóa và giải tuần tự hóa MoonBit (Native và Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![So sánh kích thước mã hóa MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
