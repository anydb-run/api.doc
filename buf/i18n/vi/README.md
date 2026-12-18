# buf

Thư viện đọc ghi số nguyên big-endian/little-endian với bộ đệm byte mở rộng zero-copy, bộ đệm đọc luồng trượt và hỗ trợ các mục tiêu Native, Wasm-GC, Wasm và JS.

Dùng `FixedArray[Byte]` làm bộ lưu trữ liên tục tầng dưới, phía ghi `ByteBuf` cung cấp ghi số nguyên nội tuyến và ghi lại tại chỗ, phía đọc `ReadBuf` cung cấp cửa sổ trượt với thời gian tuyến tính trung bình và truy xuất số nguyên, ASCII, UTF-8 cũng như ký tự phân định dòng mà không sao chép, đồng thời thu nhỏ và trả lại bộ nhớ khi rảnh.

## Ví dụ sử dụng

Nhập vào `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
}
```

Sử dụng `ByteBuf` để lắp ráp thông điệp nhị phân và ghi lại độ dài, sử dụng `ReadBuf` để phân tích luồng gói dữ liệu:

```moonbit
// Tạo bộ đệm ghi theo gợi ý dung lượng, ghi tuần tự định danh, độ dài giữ chỗ và dữ liệu tải
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// Sử dụng bộ đệm đọc trượt để đọc tăng dần các trường và ký tự phân định dòng
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## Mô tả giao diện

### Bộ đệm ghi

- `ByteBuf(capacity?)`: Tạo bộ đệm ghi theo dung lượng khởi tạo tùy chọn
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: Truy vấn số byte đã ghi, dung lượng tầng dưới và `FixedArray[Byte]`
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: Tái sử dụng bộ đệm, điều chỉnh độ dài hoặc thu nhỏ khi rảnh
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: Thêm một byte, đoạn mảng cố định, `BytesView`, văn bản UTF-8 và số nguyên thập phân không cấp phát
- `utf8_byte_length(text)`: Tính toán không cấp phát độ dài UTF-8 tương ứng với byte của `write_string_utf8`
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: Thêm số nguyên little-endian và ghi lại tại chỗ
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: Thêm số nguyên big-endian và ghi lại tại chỗ
- `view()` / `to_bytes()`: Trả về `BytesView` không sao chép của vùng đã ghi hoặc xuất ra `Bytes` bất biến

### Bộ đệm đọc trượt

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: Tạo bộ đệm đọc luồng với dung lượng thường trú và giới hạn thu hồi khi rảnh
- `push(chunk)` / `consume(n)` / `clear()`: Thêm phân đoạn, dịch chuyển cửa sổ tiêu thụ về trước, và thu nhỏ về dung lượng thường trú khi tiêu thụ vượt giới hạn và được đặt lại
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: Truy vấn cửa sổ chưa đọc, hỗ trợ đọc theo chỉ số, cắt lát chế độ xem không sao chép và trích xuất byte
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: Đọc số nguyên big-endian và little-endian không sao chép
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: Phân tích số nguyên ASCII thập phân có dấu và kiểm tra tràn không cấp phát dựa trên SWAR
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: Kiểm tra ASCII không sao chép, so sánh bỏ qua chữ hoa chữ thường và giải mã chuỗi
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: Tìm vị trí một byte, CRLF và dòng trống

### Công cụ chuyển đổi bộ đệm cố định và byte văn bản

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`: Đọc số nguyên tại độ lệch chỉ định trong `BytesView`
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`: Đọc ghi trực tiếp little-endian cho `FixedArray[Byte]`
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`: Chuyển đổi hai chiều giữa byte Latin-1 và chuỗi JS một byte

## Đánh giá hiệu năng

${ ./bench.md }

Xem mã nguồn đánh giá và tập lệnh vẽ biểu đồ tại [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench).
