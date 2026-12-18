# buf

ნულოვანი ნაკოპირების მასშტაბირებადი ბაიტების ბუფერი, გადაშენადი ნაკადური წაკითხვის ბუფერი და მცირე/დიდი ენდიანობის მთელი რიცხვების წაკითხვა-წერის ბიბლიოთეკა, რომელიც ამავდროულად მხარს უჭერს Native, Wasm-GC, Wasm და JS მიზნებს.

საბაზისო უწყვეტ შესანახად გამოიყენება `FixedArray[Byte]`. წერის მხარეს `ByteBuf` უზრუნველყოფს მთელი რიცხვების ინლაინ წერასა და ადგილზე დაბრუნებას, ხოლო წაკითხვის მხარეს `ReadBuf` — საშუალოდ წრფივი დროის მქონე გადაშენად ფანჯარასა და ნულოვანი ნაკოპირების მთელი რიცხვების, ASCII-ს, UTF-8-ისა და სტრიქონის გამყოფების მოძიებას; უქმობისას კი მოცულობას შემცირებთ და მეხსიერებას უკან ბრუნავს.

## გამოყენების მაგალითი

`moon.pkg`-ში ჩართვა:

```moonbit
import {
  "anydb/api/buf",
}
```

`ByteBuf`-ით შეკრიბეთ ბინარული შეტყობინებები და ადგილზე დაბრუნეთ სიგრძე, ხოლო `ReadBuf`-ით ნაკადურად განასაზღვრეთ პაკეტები:

```moonbit
// შექმენით წერის ბუფერი მოცემული მოცულობით, თანმიმდევრულად ჩაწერეთ იდენტიფიკატორი, სიგრძისთვის გამოყოფილი ადგილი და მონაცემები
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// გამოიყენეთ გადაშენადი წაკითხვის ბუფერი ველებისა და სტრიქონის გამყოფების ეტაპობრივად წასაკითხად
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## ინტერფეისების აღწერა

### წერის ბუფერი

- `ByteBuf(capacity?)`: არჩევითი საწყისი მოცულობით წერის ბუფერის შექმნა
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: დაწერილი ბაიტების რაოდენობის, საბაზისო მოცულობისა და `FixedArray[Byte]`-ის შემოწმება
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: ბუფერის ხელახლა გამოყენება, სიგრძის შეცვლა ან უქმობისას მოცულობის შემცირება
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: ერთი ბაიტი, მუდმივი სიგრძის მასივის მონაკვეთი, `BytesView`, UTF-8 ტექსტი და ნულგადახვევის მქონე ათობითი მთელი რიცხვის დამატება
- `utf8_byte_length(text)`: ნულგადახვევის მქონე UTF-8 სიგრძის გამოთვლა, რომელიც ემთხვევა `write_string_utf8`-ის მიერ დაწერილ ბაიტებს
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: მცირე ენდიანობის მთელი რიცხვების დამატება და ადგილზე დაბრუნება
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: დიდი ენდიანობის მთელი რიცხვების დამატება და ადგილზე დაბრუნება
- `view()` / `to_bytes()`: დაწერილი მონაკვეთის ნულოვანი ნაკოპირების `BytesView`-ის დაბრუნება ან უცვლელი `Bytes`-ის ექსპორტი

### გადაშენადი წაკითხვის ბუფერი

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: ნაკადური წაკითხვის ბუფერის შექმნა მუდმივი მოცულობითა და უქმობისას დასაბრუნებელი მეხსიერების ზედა ზღვრით
- `push(chunk)` / `consume(n)` / `clear()`: მონაკვეთების დამატება, წაკითხვის ფანჯრის წინ გადატანა და ზღვრის გადაჭარბების შემდეგ წაკითხვის ნულზე დაბრუნებისას მუდმივ მოცულობამდე შემცირება
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: წაუკითხავი ფანჯრის შემოწმება, ინდექსით წაკითხვის მხარდაჭერა, ნულოვანი ნაკოპირების ხედვის მონაკვეთების მიღება და ბაიტების ამოღება
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: ნულოვანი ნაკოპირებით დიდი და მცირე ენდიანობის მთელი რიცხვების წაკითხვა
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: SWAR-ზე დაფუძნებული ნულგადახვევის მქონე ნიშნითი ათობითი ASCII მთელი რიცხვის გაანალიზება და ზედმეტობის შემოწმება
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: ნულოვანი ნაკოპირებით ASCII შემოწმება, რეგისტრის უგულებელყოფითი შედარება და სტრიქონის დეკოდირება
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: ერთი ბაიტი, CRLF-ისა და ცარიელი სტრიქონის გამყოფის პოზიციების მოძიება

### მუდმივი ბუფერები და ტექსტის ბაიტებში გარდაქმნის ინსტრუმენტები

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`: `BytesView`-ში მითითებულ ოფსეტზე მთელი რიცხვების წაკითხვა
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`: `FixedArray[Byte]`-ისთვის მცირე ენდიანობის პირდაპირი წაკითხვა და წერა
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`: Latin-1 ბაიტებისა და ერთბაიტიანი JS სტრიქონების ორმხრივი გარდაქმნა

## წარმადობის შეფასება

${ ./bench.md }

შეფასების საწყისი კოდისა და გრაფიკების სკრიპტებისთვის იხილეთ [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench).
