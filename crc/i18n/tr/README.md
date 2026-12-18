# crc

Tamamen MoonBit ile yazılmış bir döngüsel yedeklilik denetimi (CRC) kütüphanesi; Native, Wasm-GC, Wasm ve JS hedeflerini destekler.

Dahili olarak CRC16-XMODEM, CRC16-CCITT-FALSE ve paralel tablo sorgulama optimizasyonuna sahip CRC32 ile CRC32C'yı barındırır; artımlı akış hesaplayıcıları ve GF(2) matris birleştirme arayüzleri sunar.

## Kullanım örnekleri

`moon.pkg` dosyasına ekleyin:

```moonbit
import {
  "anydb/api/crc",
}
```

Tek seferde hesaplayın veya parçalı artımlı hesaplama ile denetim toplamlarını birleştirin:

```moonbit
// CRC16-XMODEM, CRC32 ve CRC32C'yi tek seferde hesaplayın
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// Parçalı artımlı hesaplama sonrası sıfırlayıp yeniden kullanın
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// Orijinal veriye ihtiyaç duymadan iki veri parçasının denetim toplamlarını birleştirin
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## Algoritmalar ve özellikler

- Tüm arayüzler `BytesView` kabul eder; parçalı okuma için kopyalama gerekmez
- CRC32 ve CRC32C dilimlenmiş tablo sorgulama ana döngüsü kullanır; her yinelemede birden çok bayt aynı anda işlenerek büyük veri bloklarında iş hacmi artırılır
- `crc32_combine` ve `crc32c_combine`, GF(2) matrislerinin hızlı üs alma yöntemine dayanarak parçalı denetim toplamlarını logaritmik sürede birleştirir

## Arayüz açıklamaları

### On altı bit denetim

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)`: Bayt dilimi veya yalnızca ASCII dizgisi için CRC16-XMODEM'i tek seferde hesaplar (başlangıç değeri tamamen sıfırdır; küme yuvası karma değerleri için uygundur)
- `crc16_ccitt(data)`: CRC16-CCITT-FALSE'i tek seferde hesaplar
- `Crc16::xmodem()` / `Crc16::ccitt()`: Artımlı hesaplayıcı oluşturur; `update(chunk)`, `finalize()`, `reset()` ile birlikte kullanılır

### Otuz iki bit denetim

- `crc32(data)` / `crc32c(data)`: IEEE 802.3 ve Castagnoli denetim toplamlarını tek seferde hesaplar
- `Crc32::ieee()` / `Crc32::castagnoli()`: Artımlı hesaplayıcı oluşturur; `update(chunk)`, `finalize()`, `reset()` ile birlikte kullanılır
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)`: Bitişik iki denetim toplamını birleştirerek birleştirilmiş verinin denetim toplamını oluşturur

Kaynak kod ve testler için [crc](https://github.com/anydb-run/api/tree/main/crc) adresine bakın.
