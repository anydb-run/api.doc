# icode-gen

Công cụ dòng lệnh tạo mã tĩnh của `anydb/icode`, dựa trên trình phân tích cú pháp chính thức `moonbitlang/parser` để giải thích các thuộc tính bên ngoài `#icode.*` và tạo mã mã hóa/giải mã không dùng phản xạ.

## Cài đặt

```bash
moon install anydb/icode/icode-gen
```

Mặc định được cài đặt vào `~/.moon/bin/icode-gen`.

## Cách dùng dòng lệnh

Thực thi tại thư mục gốc của dự án hoặc thư mục được chỉ định:

```bash
# Quét thư mục hiện tại và tạo hoặc cập nhật các tệp *.icode.mbt
icode-gen

# Chỉ quét gói hoặc tệp được chỉ định
icode-gen src/model.mbt lib/

# Kiểm tra xem tệp đã tạo có mới nhất không (phù hợp cho CI, nếu hết hạn sẽ trả về mã thoát khác không)
icode-gen --check
```

## Cấu hình và chú thích

Cấu hình `moon.pkg` trong thư mục gói sử dụng `#icode.*` (thuộc tính công cụ bên ngoài dạng hai đoạn vốn không phát sinh cảnh báo, không cần chặn bất kỳ cảnh báo nào của trình biên dịch):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

`icode-gen` sẽ tự động đọc `@biệt danh` trong `moon.pkg` của thư mục gói (mặc định là `@icode`; nếu nhập trực tiếp `"anydb/icode/lib"` mà không có biệt danh thì sẽ dùng `@lib`).

Các kiểu và chú thích trường được hỗ trợ:

- `#icode._`: tạo đồng thời bộ mã hóa và bộ giải mã
- `#icode.encode` / `#icode.decode`: chỉ tạo logic mã hóa hoặc chỉ tạo logic giải mã (có thể đánh dấu riêng lẻ hoặc kết hợp)
- `#icode.default` (đánh dấu trên struct hoặc trường cuối): cho phép điền các trường cuối bị thiếu theo `Default::default()` khi giải mã dữ liệu cũ
- `#icode.default(expr)` (đánh dấu trên trường): trường bị thiếu được khởi tạo bằng biểu thức mặc định tùy chỉnh
- `#icode.skip`: bỏ qua tuần tự hóa và phản tuần tự hóa của trường này

## Quy tắc quét thư mục

`icode-gen` chỉ xử lý các tệp mã nguồn `.mbt` thông thường, bỏ qua `*.icode.mbt`, `*_test.mbt` và `*_wbtest.mbt`. Khi quét, công cụ sẽ tự động bỏ qua các thư mục xây dựng, phụ thuộc và ẩn sau đây, đồng thời không đi theo liên kết tượng trưng để tránh lỗi do liên kết treo:

- Mọi thư mục bắt đầu bằng dấu `.` (như `.git`, `.mooncakes`, `.repos`, `.agents`)
- Các thư mục `_build`, `target`, `node_modules`, `doc`, `_tmpl` và thư mục ký hiệu gỡ lỗi `*.dSYM`
