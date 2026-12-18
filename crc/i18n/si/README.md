# crc

මූලිකව MoonBit මගින් ක්‍රියාත්මක කරන ලද සංචාරක අතිරේක පරීක්ෂණ (CRC) පුස්තකාලයක් වන අතර, Native, Wasm-GC, Wasm සහ JS ඉලක්ක සඳහා සහාය දක්වයි.

CRC16-XMODEM, CRC16-CCITT-FALSE, සහ සමාන්තර තේරුම්-කුටු ප්‍රශස්තිකරණයෙන් සපුරුල් කරන CRC32 සහ CRC32C ඇතුළත් වේ; තවද වර්ධිත ප්‍රවාහ ගණනය-උපකරණය සහ GF(2) න්‍යාස ඒකාබද්ධ-අතුරුමුහුණත් ද ලබා දෙයි.

## භාවිත උදාහරණ

`moon.pkg` තුළ ඇතුළත් කරන්න:

```moonbit
import {
  "anydb/api/crc",
}
```

එකවර ගණනය කිරීම හෝ කොටස්-වර්ධිත ගණනය කර පරීක්ෂණ-මුද්දර ඒකාබද්ධ කිරීම:

```moonbit
// CRC16-XMODEM, CRC32 සහ CRC32C එකවර ගණනය කිරීම
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// කොටස්-වර්ධිත ගණනයෙන් පසු ප්‍රතිස්ථාපනය කර නැවත භාවිත කිරීම
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// මුල් දත්ත නොමැතිව දත්ත-කොටස් දෙකක පරීක්ෂණ-මුද්දර ඒකාබද්ධ කිරීම
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## ඇල්ගොරිතම සහ විශේෂාංග

- සියලුම අතුරුමුහුණත් `BytesView` පිළිගනී; කොටස්-කියවීමට පිටපත් කිරීම අවශ්‍ය නොවේ
- CRC32 සහ CRC32C කැපුම්-තේරුම්-කුටු ප්‍රධාන චක්‍ර භාවිතා කරන අතර, එක් පුනරාවර්තනයකදීම බයිට් කිහිපයක් පරිණාමය කර විශාල දත්ත-ප්‍රමාණවල ප්‍රවාහ-වේගය වැඩි කරයි
- `crc32_combine` සහ `crc32c_combine` GF(2) න්‍යාසයේ වේගවත් ඝාත-ක්‍රමය මත පදනම් වන අතර, ලඝු-ගණක කාලයකින් කොටස්-පරීක්ෂණ-මුද්දර ඒකාබද්ධ කරයි

## අතුරුමුහුණත් විස්තර

### බිට්-සයා පරීක්ෂණ

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)`: බයිට්-කැපුමක හෝ පිරිසිදු ASCII පෙළක CRC16-XMODEM එකවර ගණනය කරයි (ආරම්භක අගය සියලුම ශුන්ය; ක්ලස්ටර් ස්ලොට් හැෂ් සඳහා සුදුසුය)
- `crc16_ccitt(data)`: CRC16-CCITT-FALSE එකවර ගණනය කරයි
- `Crc16::xmodem()` / `Crc16::ccitt()`: වර්ධිත ගණනය-උපකරණයක් නිර්මාණය කරයි; `update(chunk)`, `finalize()`, `reset()` සමඟ භාවිතා කරන්න

### බිට්-දොළහත්-දෙක පරීක්ෂණ

- `crc32(data)` / `crc32c(data)`: IEEE 802.3 සහ Castagnoli පරීක්ෂණ-මුද්දර එකවර ගණනය කරයි
- `Crc32::ieee()` / `Crc32::castagnoli()`: වර්ධිත ගණනය-උපකරණයක් නිර්මාණය කරයි; `update(chunk)`, `finalize()`, `reset()` සමඟ භාවිතා කරන්න
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)`: අසල්වැසි දත්ත-කොටස් දෙකක පරීක්ෂණ-මුද්දර ඒකාබද්ධ කර, ඒවා සම්බන්ධ-කළ දත්තවල පරීක්ෂණ-මුද්දර ලෙස ලබා දෙයි

මූල-කේතය සහ පරීක්ෂණ [crc](https://github.com/anydb-run/api/tree/main/crc) හි දැක්වේ.
