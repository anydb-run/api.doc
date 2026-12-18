# icode/lib

Thư viện cốt lõi tuần tự hóa và giải tuần tự hóa nhị phân dạng cột của MoonBit, hướng đến hai mục tiêu Native (LLVM) và Wasm-GC.

Các trường cùng loại được sắp xếp lại và nén theo cột, cân bằng giữa kích thước nhỏ và thông lượng cao, đồng thời giữ giao thức byte little-endian nhất quán với phiên bản Rust của `icode`.

## Đánh giá hiệu năng

${ ./bench.md }

## Ví dụ cài đặt và sử dụng

Cài đặt các phụ thuộc và công cụ tạo mã:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Nhập runtime vào `moon.pkg` (`#icode.*` thuộc không gian tên thuộc tính công cụ bên ngoài của MoonBit, không gây cảnh báo trình biên dịch):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

Thêm đánh dấu `#icode._` lên struct hoặc enum, chạy `icode-gen` để tạo mã mã hóa/giải mã `*.icode.mbt` rồi gọi trực tiếp:

```moonbit
// Mã hóa và giải mã trực tiếp
let raw = @icode.encode(value)
let restored : MyType = @icode.decode(raw)

// Tái sử dụng bộ đệm đầu ra để giảm phân bổ bộ nhớ
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Tùy chỉnh giới hạn độ dài giải mã (chống đầu vào độc hại bị biến dạng)
let checked : MyType = @icode.decode_with_limit(bytes, 1048576)
```

## Giao diện cốt lõi

- `encode`: Tuần tự hóa giá trị đã triển khai `Encode` thành luồng byte little-endian xác định
- `encode_with_out`: Tái sử dụng bộ đệm `Out` để tuần tự hóa
- `decode`: Giải mã giá trị đã triển khai `Decode` bằng giới hạn mặc định, ném `IcodeError` khi thất bại
- `decode_with_limit`: Giải mã bằng giới hạn độ dài cột tùy chỉnh
- `Out::new` / `Out::clear`: Tạo và đặt lại bộ đệm mã hóa có thể tái sử dụng
- `IcodeError`: Enum lỗi giải mã (bao gồm vượt giới hạn, mã hóa sai, kiểm tra UTF-8 thất bại, khóa trùng, v.v.)
