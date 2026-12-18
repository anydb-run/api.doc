# crc

Visiškai „MoonBit“ realizuota ciklinės perteklinės patikros biblioteka, vienu metu palaikanti Native, Wasm-GC, Wasm ir JS taikinius.

Integruoti CRC16-XMODEM, CRC16-CCITT-FALSE, taip pat lygiagrečia lentelių paieška optimizuoti CRC32 ir CRC32C, be to, pateikiami inkrementiniai srautiniai skaičiuotuvai ir GF(2) matricų sujungimo sąsajos.

## Naudojimo pavyzdys

Įtraukite į `moon.pkg`:

```moonbit
import {
  "anydb/api/crc",
}
```

Vienkartinis skaičiavimas arba laipsniškas skaičiavimas dalimis ir patikros sumų sujungimas:

```moonbit
// Vienkartinis CRC16-XMODEM, CRC32 ir CRC32C skaičiavimas
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// Po laipsniško skaičiavimo dalimis atstatyti ir naudoti iš naujo
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// Be pirminių duomenų galima sujungti dviejų duomenų dalių patikros sumas
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## Algoritmai ir savybės

- Visos sąsajos priima `BytesView`, skaidant nereikia kopijuoti
- CRC32 ir CRC32C naudoja skaidiniais paremtą lentelių paieškos pagrindinį ciklą; kiekvienoje iteracijoje vienu metu apdorojama po kelis baitus, siekiant padidinti didelių duomenų kiekių pralaidumą
- `crc32_combine` ir `crc32c_combine` grindžiami GF(2) matricų spartaus kėlimo laipsniu operacija ir logaritminiu laiku sujungia dalių patikros sumas

## Sąsajų aprašymas

### Šešiolikos bitų patikra

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)`: vienkartinis baitų skaidinio arba vien ASCII simbolių eilutės CRC16-XMODEM skaičiavimas (pradinė reikšmė – visi nuliai; tinka klasterio lizdų maišai)
- `crc16_ccitt(data)`: vienkartinis CRC16-CCITT-FALSE skaičiavimas
- `Crc16::xmodem()` / `Crc16::ccitt()`: sukuria inkrementinį skaičiuotuvą, naudojamą kartu su `update(chunk)`, `finalize()`, `reset()`

### Trisdešimties dviejų bitų patikra

- `crc32(data)` / `crc32c(data)`: vienkartinis IEEE 802.3 ir Castagnoli patikros sumų skaičiavimas
- `Crc32::ieee()` / `Crc32::castagnoli()`: sukuria inkrementinį skaičiuotuvą, naudojamą kartu su `update(chunk)`, `finalize()`, `reset()`
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)`: sujungia dviejų gretimų dalių patikros sumas į sujungtų duomenų patikros sumą

Šaltinio kodą ir testus rasite [crc](https://github.com/anydb-run/api/tree/main/crc).
