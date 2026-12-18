# buf

Sıfır kopyalamalı ölçeklenebilir bayt tamponu, kayan akış okuma tamponu ve büyük/azel tamsayı okuma-yazma kütüphanesi; Native, Wasm-GC, Wasm ve JS hedeflerini destekler.

Alt katman sürekli depolama olarak `FixedArray[Byte]` kullanılır; yazma tarafındaki `ByteBuf` satır içi tamsayı yazma ve yerinde geri doldurma sağlar, okuma tarafındaki `ReadBuf` amortize lineer zamanlı kayan pencere ile sıfır kopyalamalı tamsayı, ASCII, UTF-8 ve satır ayırıcı araması sunar ve boşta düşüşte belleği küçülterek geri verir.

## Kullanım örnekleri

`moon.pkg` dosyasına dahil edin:

```moonbit
import {
  "anydb/api/buf",
}
```

`ByteBuf` kullanarak ikili mesajları oluşturun ve uzunluk alanını geri doldurun; `ReadBuf` kullanarak veri paketlerini akış halinde ayrıştırın:

```moonbit
// Kapasite önerisine göre yazma tamponu oluştur, kimlik, yer tutucu uzunluk ve yükü sırayla yaz
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// Kayan okuma tamponu ile alanları ve satır ayırıcılarını artımlı oku
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## Arayüz açıklaması

### Yazma tamponu

- `ByteBuf(capacity?)`：İsteğe bağlı başlangıç kapasitesine göre yazma tamponu oluşturur
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: Yazılan bayt sayısını, alt katman kapasitesini ve `FixedArray[Byte]` yapısını sorgular
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: Tamponu yeniden kullanır, uzunluğu ayarlar veya boşta iken küçültür
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: Tek bayt, sabit uzunluklu dizi parçası, `BytesView`, UTF-8 metin ve sıfır tahsisli onluk tamsayı ekler
- `utf8_byte_length(text)`: `write_string_utf8` ile aynı bayt uzunluğundaki UTF-8 uzunluğunu sıfır tahsisle hesaplar
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: Azel tamsayı ekleme ve yerinde geri doldurma
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: Büyükel tamsayı ekleme ve yerinde geri doldurma
- `view()` / `to_bytes()`: Yazılmış aralık için sıfır kopyalamalı `BytesView` döndürür veya değiştirilemez `Bytes` dışa aktarır

### Kayan okuma tamponu

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: Kalıcı kapasite ve boşta geri alma sınırı olan akış okuma tamponu oluşturur
- `push(chunk)` / `consume(n)` / `clear()`: Parça ekler, tüketme penceresini ileri taşır ve sınırı aşıp tüketim sıfıra düşerse kalıcı kapasiteye küçülterek geri döner
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: Okunmamış pencereyi sorgular, indeksli okuma, sıfır kopyalamalı görünüm dilimleme ve bayt çıkarmayı destekler
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: Kopyasız büyükel ve azel tamsayı okuma
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: SWAR tabanlı, sıfır tahsisli, işaretli onluk ASCII tamsayı ayrıştırma ve taşma denetimi
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: Sıfır kopyalamalı ASCII denetimi, büyük/küçük harf gözetmeyen karşılaştırma ve dize kod çözme
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: Tek bayt, CRLF ve boş satır ayırıcı konumlarını bulur

### Sabit tampon ve metin-bayt dönüştürme araçları

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`: `BytesView` içinde belirtilen ofsetteki tamsayıları okur
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`: `FixedArray[Byte]` yapısına yönelik azel doğrudan okuma/yazma
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`: Latin-1 baytları ile tek baytlı JS dizesi arasında çift yönlü dönüştürme

## Performans değerlendirmesi

${ ./bench.md }

Değerlendirme kaynak kodu ve grafik betiği için [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench) adresine bakın.
