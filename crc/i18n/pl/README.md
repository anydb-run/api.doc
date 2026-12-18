# crc

Biblioteka sum kontrolnych CRC zaimplementowana w czystym MoonBit, obsługująca jednocześnie cele Native, Wasm-GC, Wasm i JS.

Wbudowane algorytmy CRC16-XMODEM i CRC16-CCITT-FALSE oraz zoptymalizowane równoległą tablicą CRC32 i CRC32C; udostępnia inkrementalny kalkulator strumieniowy i interfejs łączenia oparty na macierzach GF(2).

## Przykład użycia

Import w `moon.pkg`:

```moonbit
import {
  "anydb/api/crc",
}
```

Obliczenie jednorazowe lub inkrementalne w blokach z późniejszym połączeniem sum kontrolnych:

```moonbit
// Oblicz jednorazowo CRC16-XMODEM, CRC32 i CRC32C
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// Po inkrementalnym obliczeniu w blokach zresetuj i użyj ponownie
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// Połączenie sum kontrolnych dwóch fragmentów bez dostępu do danych źródłowych
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## Algorytmy i właściwości

- Wszystkie interfejsy przyjmują `BytesView`, co pozwala na odczyt fragmentów bez kopiowania danych
- CRC32 i CRC32C wykorzystują pętlę główną opartą na równoległej tablicy wyszukiwania; w każdej iteracji przetwarzane jest wiele bajtów, co zwiększa przepustowość przy dużych zbiorach danych
- `crc32_combine` i `crc32c_combine` opierają się na szybkim potęgowaniu macierzy GF(2), łącząc sumy kontrolne fragmentów w czasie logarytmicznym

## Opis interfejsów

### Suma kontrolna 16-bitowa

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)`: oblicza jednorazowo CRC16-XMODEM dla fragmentu bajtów lub czystego ciągu ASCII (wartość początkowa to same zera, co nadaje się do haszowania gniazd w klastrze)
- `crc16_ccitt(data)`: oblicza jednorazowo CRC16-CCITT-FALSE
- `Crc16::xmodem()` / `Crc16::ccitt()`: tworzy inkrementalny kalkulator do użycia z metodami `update(chunk)`, `finalize()` i `reset()`

### Suma kontrolna 32-bitowa

- `crc32(data)` / `crc32c(data)`: oblicza jednorazowo sumy kontrolne IEEE 802.3 i Castagnoli
- `Crc32::ieee()` / `Crc32::castagnoli()`: tworzy inkrementalny kalkulator do użycia z metodami `update(chunk)`, `finalize()` i `reset()`
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)`: łączy sumy kontrolne dwóch sąsiadujących fragmentów w sumę kontrolną połączonych danych

Kod źródłowy i testy: [crc](https://github.com/anydb-run/api/tree/main/crc).
