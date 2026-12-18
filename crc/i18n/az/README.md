# crc

Tamamilə MoonBit-də həyata keçirilmiş dövrü artıqlıq yoxlaması kitabxanası; Native, Wasm-GC, Wasm və JS hədəflərini dəstəkləyir.

Daxili olaraq CRC16-XMODEM, CRC16-CCITT-FALSE, eləcə də paralel cədvəl optimallaşdırmasından istifadə edən CRC32 və CRC32C alqoritmləri mövcuddur; həmçinin artımlı axın hesablayıcısı və GF(2) matrislərinin birləşdirilməsi interfeysi təqdim olunur.

## İstifadə nümunəsi

`moon.pkg` faylında əlavə edin:

```moonbit
import {
  "anydb/api/crc",
}
```

Yoxlama cəmini birdəfəlik hesablayın və ya bloklar üzrə artımlı hesablayıb birləşdirin:

```moonbit
// CRC16-XMODEM, CRC32 və CRC32C-ni birdəfəlik hesablayın
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// Bloklar üzrə artımlı hesablama sonrası sıfırlayıb yenidən istifadə edin
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// Mətn olmadan iki məlumat hissəsinin yoxlama cəmlərini birləşdirin
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## Alqoritmlər və xüsusiyyətlər

- Bütün interfeyslər `BytesView` qəbul edir; hissələrə bölünmüş oxuma zamanı kopyalama tələb olunmur
- CRC32 və CRC32C dilimlənmiş cədvəl əsaslı əsas dövrədən istifadə edir; hər iterasiyada eyni anda bir neçə bayt emal edərək böyük məlumat bloklarının ötürmə qabiliyyətini artırır
- `crc32_combine` və `crc32c_combine` GF(2) matrisinin sürətli qüvvəyə qaldırılmasına əsaslanır və hissəli yoxlama cəmlərini loqarifmik zamanda birləşdirir

## Interfeys izahı

### On altı bitlik yoxlama

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)`: Bayt diliminin və ya sırf ASCII simvollarından ibarət stringin CRC16-XMODEM yoxlama cəmini birdəfəlik hesablayır (ilkin dəyər tam sıfırdır; klaster yuvalarının haşı üçün uyğundur)
- `crc16_ccitt(data)`: CRC16-CCITT-FALSE yoxlama cəmini birdəfəlik hesablayır
- `Crc16::xmodem()` / `Crc16::ccitt()`: Artımlı hesablayıcı yaradır; `update(chunk)`, `finalize()`, `reset()` metodları ilə birlikdə istifadə olunur

### Otuz iki bitlik yoxlama

- `crc32(data)` / `crc32c(data)`: IEEE 802.3 və Castagnoli yoxlama cəmlərini birdəfəlik hesablayır
- `Crc32::ieee()` / `Crc32::castagnoli()`: Artımlı hesablayıcı yaradır; `update(chunk)`, `finalize()`, `reset()` metodları ilə birlikdə istifadə olunur
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)`: Qonşu iki yoxlama cəmini birləşdirərək birləşmiş məlumatın yoxlama cəmini hesablayır

Mənbə kodu və testlər [crc](https://github.com/anydb-run/api/tree/main/crc) ünvanında yerləşir.
