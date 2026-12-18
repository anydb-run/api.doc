# buf

Sıfır köçürməli, genişlənə bilən bayt buferi, sürüşən axın oxuma buferi və kiçik-/böyük-uclu tam ədəd oxu-yazma kitabxanası; Native, Wasm-GC, Wasm və JS hədəflərini dəstəkləyir.

`FixedArray[Byte]` alt qatda ardıcıl yaddaş kimi istifadə olunur; yazma tərəfində `ByteBuf` daxili tam ədəd yazma və yerində yenidən doldurma təmin edir, oxuma tərəfində `ReadBuf` isə orta xətti vaxt tələb edən sürüşən pəncərə ilə sıfır köçürməli tam ədəd, ASCII, UTF-8 və sətir ayırıcılarının axtarışını təmin edir, aktivlik olmadıqda isə yaddaş geri qaytarılaraq kiçildilir.

## İstifadə nümunəsi

`moon.pkg` faylına daxil edin:

```moonbit
import {
  "anydb/api/buf",
}
```

`ByteBuf` vasitəsilə ikili mesajı formalaşdırın və uzunluğunu yerində yenidən doldurun, `ReadBuf` vasitəsilə isə paket məlumatlarını axın şəklində ayırın:

```moonbit
// Göstərilən tutuma görə yazma buferi yaradın, ardıcıllıqla identifikatoru, yer tutan uzunluğu və yükü yazın
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// Sürüşən oxuma buferindən sahələri və sətir ayırıcılarını addım-addım oxuyun
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## Arayüz izahı

### Yazma buferi

- `ByteBuf(capacity?)`: İstəyə bağlı ilkin tutumla yazma buferi yaradır
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: Yazılmış bayt sayını, alt qat tutumunu və `FixedArray[Byte]` strukturunu soruşur
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: Buferi yenidən istifadə, uzunluğu tənzimləmə və ya aktivlik olmadıqda kiçiltmə
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: Tək bayt, sabit uzunluqlu massiv hissəsi, `BytesView`, UTF-8 mətni və sıfır ayrılma ilə onluq tam ədəd əlavə edir
- `utf8_byte_length(text)`: `write_string_utf8` ilə eyni bayt uzunluğuna malik UTF-8 uzunluğunu sıfır ayrılma ilə hesablayır
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: Kiçik-uclu tam ədədlərin əlavə edilməsi və yerində yenidən doldurulması
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: Böyük-uclu tam ədədlərin əlavə edilməsi və yerində yenidən doldurulması
- `view()` / `to_bytes()`: Yazılmış aralığın sıfır köçürməli `BytesView` nümayişini qaytarır və ya dəyişməz `Bytes` formatına çıxarır

### Sürüşən oxuma buferi

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: Daimi tutum və aktivlik olmadıqda geri qaytarılma həddi olan axın oxuma buferi yaradır
- `push(chunk)` / `consume(n)` / `clear()`: Yeni hissəcik əlavə edir, istehlak pəncərəsini irəli sürür və hədd aşdıqda istehlak sıfırlanınca daimi tutuma qədər kiçildir
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: Oxunmamış pəncərəni soruşur, indekslə oxuma, sıfır köçürməli görünüş dilimləməsi və bayt çıxarılmasını dəstəkləyir
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: Köçürməsiz böyük- və kiçik-uclu tam ədəd oxuması
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: SWAR əsaslı, sıfır ayrılma ilə işarəli onluq ASCII tam ədədinin ayrılması və daşma yoxlaması
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: Sıfır köçürməli ASCII yoxlaması, böyük-kiçik hərfləri nəzərə almayan müqayisə və mətnin kodunu açma
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: Tək bayt, CRLF və boş sətir ayırıcılarının mövqeyini axtarır

### Sabit bufer və mətn-bayt çevirmə alətləri

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`: `BytesView` daxilində göstərilən ofsetdəki tam ədədi oxuyur
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`: `FixedArray[Byte]` üçün birbaşa kiçik-uclu oxu-yazma
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`: Latin-1 baytları ilə tək baytlı JS stringləri arasında qarşılıqlı çevirmə

## Performans qiymətləndirməsi

${ ./bench.md }

Qiymətləndirmə mənbə kodu və qrafik çəkmə skripti [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench) ünvanında yerləşir.
